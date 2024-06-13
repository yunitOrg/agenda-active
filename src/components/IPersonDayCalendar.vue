<template>
  <div idm-ctrl="idm_module" :id="moduleObject.id" :idm-ctrl-id="moduleObject.id" class="IPersonDayCalendar_app">
    <div class="scroll_block">
      <LeaderAgendaHeader :ref="moduleObject.id" :moduleObject="moduleObject" :propData="propData" @updateHeadParams="updateHeadParams" @exportData="exportData" >
      </LeaderAgendaHeader>
      <div class="table">
        <div class="table_header flex_between">
          <div v-for="(item,index) in table_header" :key="index" class="cell">
            {{ item.label }}
          </div>
        </div>
        <div class="table_body">
          <vue-scroll :ops="scrollOps">
            <div v-for="(item,index) in data_list" :key="index" class="row flex_between">
              <div v-for="(item1,index1) in table_header" :key="index1" class="cell">
                <template v-if="item1.value == 'date'">
                  {{ item[item1.value] }}
                </template>
                <template v-else>
                  <div @click="handleClickAgendaItem(item2)" v-for="(item2,index2) in item[item1.value]" class="agenda_item pointer" :key="index2">
                    <span class="content" :class="item2.jjcd == 1 ? 'important' : ''">{{ item2.bt }}</span>
                    <span v-if="item2.start_time" class="time" :class="item2.jjcd == 1 ? 'important' : ''">({{ item2.start_time }})</span>
                  </div>
                  <!-- <div @click="addAgendaItem(item)" class="agenda_item_add">
                    <SvgIcon icon-class="add"></SvgIcon>
                  </div> -->
                </template>
              </div>
            </div>
          </vue-scroll>
        </div>
      </div>
    </div>
    <LeaderAgendaFooter></LeaderAgendaFooter>
  </div>
</template>

<script>
import LunarCalendar from "lunar-calendar" //获取二十四节气和农历日期

import LeaderAgendaHeader from "@/commonComponents/LeaderAgendaHeader.vue"
import LeaderAgendaFooter from "@/commonComponents/LeaderAgendaFooter.vue"
import vueScroll from '@/mixins/vueScroll.js'

export default {
  name: 'IPersonDayCalendar',
  components:{
    LeaderAgendaHeader,
    LeaderAgendaFooter
  },
  mixins: [vueScroll],
  data(){
    return {
      moduleObject:{},
      propData:this.$root.propData.compositeAttr||{
        showFilterContent: false,
        calendarType: 'day'
      },
      table_header: [
        {
          label: '时间',
          value: 'date'
        },
        {
          label: '',
          value: 'data'
        }
      ],
      form_data: {},
      data_list: [
        {
          time: 9,
          data: []
        },
        {
          time: 10,
          data: []
        },
        {
          time: 11,
          data: []
        },
        {
          time: 12,
          data: []
        }
      ],
    }
  },
  props: {
  },
  created() {
    this.moduleObject = this.$root.moduleObject;
    this.convertAttrToStyleObject();
  },
  mounted() {
    top.window.$$agendaActive = this;
  },
  destroyed() {},
  methods:{
    addAgendaItem(item) {
      let dayType, dateStart, dateEnd;
      let time = parseInt(item.date);
      dateStart = this.form_data.day + ' ' + item.date + ':00';
      dateEnd = this.form_data.day + ' ' + item.date + ':59';
      if(time > 11) {
        dayType = 2;
      } else {
        dayType = 1;
      }
      this.propData.addAgendaCellFunction && this.propData.addAgendaCellFunction.length && IDM.invokeCustomFunctions.apply(this,[this.propData.addAgendaCellFunction,{
        dayType,
        dateStart,
        dateEnd,
        _this: this
      }])
    },
    handleClickAgendaItem(item) {
      this.propData.agendaClickFunction && this.propData.agendaClickFunction.length && IDM.invokeCustomFunctions.apply(this,[this.propData.agendaClickFunction,{
        item: item,
        _this: this
      }])
    },
    refreshData(isRefresh) {
      console.log('触发关闭弹框操作');
      IDM.layer.closeAll();
      if(isRefresh) {
        this.getInitData()
      }
    },
    updateHeadParams(params){
      console.log('更新头部组件参数',params)
      let form_data = params;
      let week_day = '';
      week_day = this.getWeekDay(form_data.day);
      this.table_header[1].label = `${form_data.day}（${week_day}）`;
      this.form_data = params;
      this.getInitData()
    },
    getWeekDay(date) {
      var a = new Array("日", "一", "二", "三", "四", "五", "六");  
      var week = new Date(date).getDay();  
      var str = "星期"+ a[week]; 
      return str 
    },
    getInitData() {
      IDM.http.get('/ctrl/scheduleEducation/queryPersonDataByDay',{
        sDate: this.form_data.day || ''
      }).then((res) => {
        if ( res.data.code == '200' ) {
          this.successData = res.data.data;
          this.data_list = res.data.data.data;
        }
      }).catch((err) => {
        console.log(err)
      })
    },
    getAssetsImg(name) {
      return IDM.url.getModuleAssetsWebPath(require(`../assets/${name}.png`),this.moduleObject)
    },
    /**
     * 主题颜色
     */
    convertThemeListAttrToStyleObject() {
      const themeList = this.propData.themeList;
      if (!themeList) {
        return;
      }
      const themeNamePrefix =
        IDM.setting &&
        IDM.setting.applications &&
        IDM.setting.applications.themeNamePrefix
          ? IDM.setting.applications.themeNamePrefix
          : "idm-theme-";
      for (var i = 0; i < themeList.length; i++) {
        var item = themeList[i];

        if (item.key != IDM.theme.getCurrentThemeInfo()) {
          //此处比对是不渲染输出不用的样式，如果页面会刷新就可以把此处放开
          continue;
        }
        IDM.setStyleToPageHead(
          "." +
            themeNamePrefix +
            item.key +
            " #" +
            (this.moduleObject.packageid || "module_demo") +
            " .ant-tabs-nav .ant-tabs-tab.ant-tabs-tab-active",
          {
            color: item.mainColor
              ? IDM.hex8ToRgbaString(item.mainColor.hex8)
              : "",
          }
        );
      }
    },
    convertAttrToStyleObject(){
      this.convertThemeListAttrToStyleObject()
      var styleObject = {};
      var styleObjectBodyRow = {};
      if(this.propData.bgSize&&this.propData.bgSize=="custom"){
        styleObject["background-size"]=(this.propData.bgSizeWidth?this.propData.bgSizeWidth.inputVal+this.propData.bgSizeWidth.selectVal:"auto")+" "+(this.propData.bgSizeHeight?this.propData.bgSizeHeight.inputVal+this.propData.bgSizeHeight.selectVal:"auto")
      }else if(this.propData.bgSize){
        styleObject["background-size"]=this.propData.bgSize;
      }
      if(this.propData.positionX&&this.propData.positionX.inputVal){
        styleObject["background-position-x"]=this.propData.positionX.inputVal+this.propData.positionX.selectVal;
      }
      if(this.propData.positionY&&this.propData.positionY.inputVal){
        styleObject["background-position-y"]=this.propData.positionY.inputVal+this.propData.positionY.selectVal;
      }
      if ( this.propData.stripe && this.propData.bgColorStripe && this.propData.bgColorStripe.hex8 ) {
        styleObjectBodyRow["background-color"] = this.propData.bgColorStripe.hex8;
      }
      for (const key in this.propData) {
        if (this.propData.hasOwnProperty.call(this.propData, key)) {
          const element = this.propData[key];
          if(!element&&element!==false&&element!=0){
            continue;
          }
          switch (key) {
            case "width":
            case "height":
              styleObject[key]=element;
              break;
            case "bgColor":
              if(element&&element.hex8){
                styleObject["background-color"]=element.hex8;
              }
              break;
            case "box":
              IDM.style.setBoxStyle(styleObject, element)
              break;
            case "bgImgUrl":
              styleObject["background-image"]=`url(${window.IDM.url.getWebPath(element)})`;
              break;
            case "positionX":
              //背景横向偏移
              
              break;
            case "positionY":
              //背景纵向偏移
              
              break;
            case "bgRepeat":
              //平铺模式
                styleObject["background-repeat"]=element;
              break;
            case "bgAttachment":
              //背景模式
                styleObject["background-attachment"]=element;
              break;
            case "border":
              IDM.style.setBorderStyle(styleObject, element)
              break;
            case "font":
              IDM.style.setFontStyle(styleObject, element)
              break;
          }
        }
      }
      window.IDM.setStyleToPageHead(this.moduleObject.id,styleObject);
      window.IDM.setStyleToPageHead( this.moduleObject.id + " .table .table_body .row:nth-child(2n)", styleObjectBodyRow );
    },
    
    propDataWatchHandle(propData){
      this.propData = propData.compositeAttr||{};
      this.convertAttrToStyleObject()
      this.getInitData()
    },
    commonParam(){
      let urlObject = IDM.url.queryObject();
      var params = {
        pageId:
          window.IDM.broadcast && window.IDM.broadcast.pageModule
            ? window.IDM.broadcast.pageModule.id
            : "",
        urlData: JSON.stringify(urlObject),
      };
      return params;
    },
    reload(){
      //请求数据源
      this.getInitData();
    },
    /**
     * 通用的获取表达式匹配后的结果
     */
    getExpressData(dataName,dataFiled,resultData){
      //给defaultValue设置dataFiled的值
      var _defaultVal = undefined;
      if(dataFiled){
        var filedExp = dataFiled;
        filedExp =
          dataName +
          (filedExp.startsWiths("[") ? "" : ".") +
          filedExp;
        var dataObject = { IDM: window.IDM };
        dataObject[dataName] = resultData;
        _defaultVal = window.IDM.express.replace.call(
          this,
          "@[" + filedExp + "]",
          dataObject
        );
      }
      //对结果进行再次函数自定义
      if(this.propData.customFunction&&this.propData.customFunction.length>0){
        var params = this.commonParam();
        var resValue = "";
        try {
          resValue = window[this.propData.customFunction[0].name]&&window[this.propData.customFunction[0].name].call(this,{
            ...params,
            ...this.propData.customFunction[0].param,
            moduleObject:this.moduleObject,
            expressData:_defaultVal,interfaceData:resultData
          });
        } catch (error) {
        }
        _defaultVal = resValue;
      }
      
      return _defaultVal;
    },
    /**
     * 组件通信：接收消息的方法
     * @param {
     *  type:"发送消息的时候定义的类型，这里可以自己用来要具体做什么，统一规定的type：linkageResult（组件联动传结果值）、linkageDemand（组件联动传需求值）、linkageReload（联动组件重新加载）
     * 、linkageOpenDialog（打开弹窗）、linkageCloseDialog（关闭弹窗）、linkageShowModule（显示组件）、linkageHideModule（隐藏组件）、linkageResetDefaultValue（重置默认值）"
     *  message:{发送的时候传输的消息对象数据}
     *  messageKey:"消息数据的key值，代表数据类型是什么，常用于表单交互上，比如通过这个key判断是什么数据"
     *  isAcross:如果为true则代表发送来源是其他页面的组件，默认为false
     * } object 
     */
    receiveBroadcastMessage(messageObject){
      console.log("组件收到消息",messageObject)
      // 配置了刷新KEY，消息类型是websocket，收到的消息对象有message并不为空
      if(this.propData.messageRefreshKey && this.propData.messageRefreshKey.length && messageObject.type === 'websocket' && messageObject.message){
        const messageData = typeof messageObject.message === 'string' && JSON.parse(messageObject.message) || messageObject.message
        const arr = this.propData.messageRefreshKey || []
        if(messageData.badgeType && arr.includes(messageData.badgeType)){
          this.reload()
        }
      }
    },
    /**
     * 组件通信：发送消息的方法
     * @param {
     *  type:"自己定义的，统一规定的type：linkageResult（组件联动传结果值）、linkageDemand（组件联动传需求值）、linkageReload（联动组件重新加载）
     * 、linkageOpenDialog（打开弹窗）、linkageCloseDialog（关闭弹窗）、linkageShowModule（显示组件）、linkageHideModule（隐藏组件）、linkageResetDefaultValue（重置默认值）",
     *  message:{实际的消息对象},
     *  rangeModule:"为空发送给全部，根据配置的属性中设定的值（值的内容是组件的packageid数组），不取子表的，比如直接 this.$root.propData.compositeAttr["attrKey"]（注意attrKey是属性中定义的bindKey）,这里的格式为：['1','2']"",
     *  className:"指定的组件类型，比如只给待办组件发送，然后再去过滤上面的值"
     *  globalSend:如果为true则全站发送消息，注意全站rangeModule是无效的，只有className才有效，默认为false
     * } object 
     */
    sendBroadcastMessage(object){
        window.IDM.broadcast&&window.IDM.broadcast.send(object);
    },
    /**
     * 交互功能：设置组件的上下文内容值
     * @param {
     *  type:"定义的类型，已知类型：pageCommonInterface（页面统一接口返回值）、"
     *  key:"数据key标识，页面每个接口设置的数据集名称，方便识别获取自己需要的数据"
     *  data:"数据集，内容为：字符串 or 数组 or 对象"
     * }
     */
    setContextValue(object) {
      console.log("统一接口设置的值", object);
    }
  }
}
</script>
<style scoped lang="scss">
.IPersonDayCalendar_app {
  position: relative;
  width: 100%;
  height: 100%;
  background: #FFFFFF;
  overflow-y: auto;
  font-family: SourceHanSansCN-Regular;
  .scroll_block{
    height: 100%;
    padding: 0px 20px 62px 20px;
  }
  .table{
    height: calc(100% - 120px);
    // margin-top: 30px;
    padding-bottom: 45px;
    .cell{
      width: 100%;
    }
    .table_header{
      background: #f9fcfe;
      .cell{
        padding: 16px 13px;
        text-align: right;
        font-size: 16px;
        line-height: 20px;
        color: #333333;
        text-align: left;
        font-weight: 500;
        border-top: 1px solid rgba(231,231,231,1);
        border-right: 1px solid rgba(231,231,231,1);
        &:nth-child(1){
          width: 100px;
          text-align: center;
          border-left: 1px solid rgba(231,231,231,1);
        }
        &:nth-child(2){
          width: calc(100% - 100px);
          text-align: center;
        }
      }
    }
    .table_body{
      height: calc(100% - 25px);
      .row{
        align-items: stretch;
        &:nth-child(1){
          .cell{
            border-top: 1px solid rgba(231,231,231,1);
          }
        }
        .isRelax{
          background: rgba(253,227,228,0.60);
        }
        .cell{
          width: 100%;
          flex-grow: 0;
          flex-shrink: 0;
          padding: 16px 13px;
          border-right: 1px solid rgba(231,231,231,1);
          border-bottom: 1px solid rgba(231,231,231,1);
          &:nth-child(1){
            width: 100px;
            text-align: center;
            border-left: 1px solid rgba(231,231,231,1);
          }
          &:nth-child(2){
            width: calc(100% - 100px);
          }
          .agenda_item{
            .leader{
              margin-right: 5px;
              color: #333333;
            }
            .content{
              margin-right: 15px;
              color: #0086D9;
            }
            .time{
              color: #0086D9;
            }
            .important{
              color: #FFA500;
            }
            .svg-icon{
              margin-left: 30px;
              cursor: pointer;
            }
          }
        }
      }
    }
  }
}
</style>
<style lang="scss">
.scroll_block::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}
.scroll_block::-webkit-scrollbar-thumb {
    background-color: #ccc;
}
.scroll_block::-webkit-scrollbar-thumb {
    min-height: 18px;
    border-radius: 4px;
}
.person_list_pop{
  .person_list_pop_row{
    margin-bottom: 10px;
    line-height: 20px;
    font-size: 15px;
    color: #666666;
    font-weight: 400;
    &:last-child{
      margin-bottom: 0;
    }
  }
}
.IDailyScheduling_app{
  .ant-select-selection{
    box-shadow: none;
    border-color: rgba(204,204,204,1);
  }
  .ant-select-selection:focus, .ant-select-selection:active{
    border-color: rgba(204,204,204,1);
    box-shadow: none;
  }
  .ant-select-focused .ant-select-selection, .ant-select-selection:focus, .ant-select-selection:active{
    border-color: rgba(204,204,204,1);
    box-shadow: none;
  }
  .ant-select-selection:hover{
    border-color: rgba(204,204,204,1);
    box-shadow: none;
  }
}
</style>