<template>
  <div class="agenda-header-main">
    <div class="agenda-header-main-top">
      <div class="top-tit">
        <span class="top-tit-icon" style="font-size: 28px;color: #0086d9">
          <svg-icon icon-class="agenda" />
        </span>
        <span>{{ this.propData.calendarType == 'day' ? curDate : curYearAndMonth }}</span>
      </div>
      <div class="top-calendar">
        <!-- 上移 -->
        <div class="calendar-arrow arrow-left" @click="calendarToggle('left')">
          <svg-icon iconClass="rectangle_left"></svg-icon>
        </div>
        <div class="calendar-container">
          <div class="calendar-container-week" v-if="weekList.length > 0 && propData.calendarType == 'week'" >
            <span>{{ weekList[0].monthAndDay }} - {{ weekList[weekList.length - 1].monthAndDay }}</span >
            <span v-if="propData.calendarType == 'week'">(第{{ weeksInYear }}周)</span>
          </div>
          <span v-if="propData.calendarType == 'day' || propData.calendarType == 'month'" class="calendar-btn" @click="curDayWeekHandle">
            <template v-if="propData.calendarType == 'day'">
              当天
            </template>
            <template v-else-if="propData.calendarType == 'month'">
              本月
            </template>
          </span>
        </div>
        <!-- 下移 -->
        <div class="calendar-arrow arrow-left" @click="calendarToggle('right')">
          <svg-icon iconClass="rectangle_right"></svg-icon>
        </div>
        <span v-if="propData.calendarType == 'week'" class="calendar-btn" @click="curDayWeekHandle">
          本周
        </span>
      </div>
      <div class="top-view">
        
      </div>
    </div>
    <div v-if="propData.showFilterContent" class="agenda-header-main-operation">
      <div class="operation-search flex_start">
        <div v-if="propData.showLeaderFilter" class="form_list flex_start">
          <div class="label">领导：</div>
          <div class="select_box">
            <a-select v-model="selected_leader" @change="handleChangeLeader"  show-search maxTagCount="1" placeholder="请选择领导" allowClear option-filter-prop="children" mode="multiple" style="min-width: 190px" :filter-option="filterOption">
              <a-select-option v-for="(item,index) in leaderList" :key="index" :value="item.leader_id">
                {{ item.leader_name }}
              </a-select-option>
            </a-select>
          </div>
        </div>
        <div v-if="propData.showDateRangeFilter" class="form_list flex_start">
          <div class="label">打印日期：</div>
          <div class="date_box">
            <a-range-picker v-model="print_date" @change="onChangePrintDate" valueFormat="YYYY-MM-DD" :placeholder="['开始日期', '结束日期']" style="width: 220px" />
          </div>
        </div>
        <div v-if="propData.showDepartFilter" class="form_list flex_start">
          <div class="label">处室：</div>
          <div class="select_box">
            <a-select v-model="selected_depart" @change="handleChangeLeader"  show-search maxTagCount="1" placeholder="请选择处室" allowClear option-filter-prop="children" style="min-width: 190px" :filter-option="filterOption">
              <a-select-option v-for="(item,index) in departList" :key="index" :value="item.id">
                {{ item.org_name }}
              </a-select-option>
            </a-select>
          </div>
        </div>
        <div v-if="propData.showDatePickerFilter" class="form_list flex_start">
          <div class="label">日期：</div>
          <div class="date_box">
            <a-date-picker v-model="date_picker" placeholder="请选择日期" valueFormat="YYYY-MM-DD" @change="e => onChangeDate(e,'day')" style="width: 180px">
            </a-date-picker>
          </div>
        </div>
        <div v-if="propData.showWeekPickerFilter" class="form_list flex_start">
          <div class="label">日期：</div>
          <div class="date_box">
            <a-week-picker v-model="week_picker" placeholder="请选择周" @change="e => onChangeDate(e,'week')" style="width: 180px" />
          </div>
        </div>
        <div v-if="propData.showMonthPickerFilter" class="form_list flex_start">
          <div class="label">日期：</div>
          <div class="date_box">
            <a-month-picker v-model="month_picker" placeholder="请选择月" @change="e => onChangeDate(e,'month')" valueFormat="YYYY-MM" style="width: 180px"/>
          </div>
        </div>

      </div>
      <div v-if="propData.operateList && propData.operateList.length" class="operation-btns">
        <span v-for="(item,index) in propData.operateList" @click="handleClickOperate(item,index)" :key="index" class="operation-btn" :style="getOperateStyle(item)">{{ item.buttonText }}</span>
      </div>
    </div>
  </div>
</template>
<script>
import locale from 'ant-design-vue/es/date-picker/locale/zh_CN';

import moment from 'moment';
import 'moment/locale/zh-cn';
moment.locale('zh-cn');
export default {
  name: "LeaderAgendaHeader",
  props: {
    moduleObject: {
      type: Object,
      default() {
        return {};
      },
    },
    propData: {
      type: Object,
      default: () => {}
    }
  },
  data() {
    return {
      locale,
      // 时间视图
      timeViewType: "week",
      // 今天
      today: "",
      // 当前日期
      curDate: "",
      // 当前月日
      curMonthAndDay: "",
      // 当前年月
      curYearAndMonth: "",
      // 周开始日期
      weekStart: "",
      // 一周数据
      weekList: [],
      // 周几中文
      weekCn: ["一", "二", "三", "四", "五", "六", "日"],
      // 第几周
      weeksInYear: "",
      // 搜索项
      // 领导列表
      leaderList: [],
      selected_leader: [],
      departList: [],
      selected_depart: [],
      print_date: [],
      date_picker: '',
      week_picker: '',
      month_picker: ''
    };
  },
  watch: {
    
  },
  created() {
    this.getLeaderList();
    this.getDepartList()
    this.initTime(moment());
    this.sendHeadParams();
  },
  methods: {
    onChangeDate(e,type) {
      console.log(e);
      if(type == 'week') {
        if(!e) {
          return
        }
        let weekList = [];
        for(let i = 1;i < 8;i++) {
          weekList.push({
            date: moment(e).day(i).format('YYYY-MM-DD'),
            monthAndDay: moment(e).day(i).format('MM月DD日')
          })
        }
        this.weekList = JSON.parse(JSON.stringify(weekList));
      } else if ( type == 'month' ) {
        this.curYearAndMonth = e;
      } else if ( type == 'day' ) {
        this.curDate = IDM.dateFormat(e,'Y-m-d');
        this.curMonthAndDay = IDM.dateFormat(e,'m月d日');
        this.curYearAndMonth = IDM.dateFormat(e,'Y-m');
      }
      this.sendHeadParams()
    },
    getOperateStyle(item) {
      let styleObject = {};
      if(item.font) {
        IDM.style.setFontStyle(styleObject,item.font)
      }
      if(item.operateListBackgroundColor && item.operateListBackgroundColor.hex8) {
        styleObject['background-color'] = item.operateListBackgroundColor.hex8;
      }
      if(item.box) {
        IDM.style.setBoxStyle(styleObject,item.box)
      }
      if(item.border) {
        IDM.style.setBorderStyle(styleObject,item.border)
      }
      return styleObject
    },
    handleClickOperate(item,index) {
      item.buttonCustomFunction && item.buttonCustomFunction.length && IDM.invokeCustomFunctions.apply(this,[item.buttonCustomFunction,{
        item,
        index,
        _this: this
      }])
    },
    onChangePrintDate(e) {
      console.log(e)
    },
    filterOption(input, option) {
      return (
        option.componentOptions.children[0].text.toLowerCase().indexOf(input.toLowerCase()) >= 0
      );
    },
    handleChangeLeader(e) {
      this.sendHeadParams();
    },
    /**
     * 今天、本周切换
     */
    curDayWeekHandle(){
      this.date_picker = '';
      this.week_picker = '';
      this.month_picker = '';
      this.initTime(moment());
      this.sendHeadParams();
    },
    /**
     * 导出
     */
    handleExport() {
      const params = {
        startDate:
          this.timeViewType === "day" ? this.curDate : this.weekList[0].date,
        endDate:
          this.timeViewType === "day"
            ? this.curDate
            : this.weekList[this.weekList.length - 1].date,
      };
      if (this.onlyView) {
        const leaders = [];
        this.leaderList.forEach((item) => {
          if (item.checked) leaders.push(item.id);
        });
        params.leaders = leaders.join(",");
      } else {
        params.leaders = this.leaderList.map((item) => item.id).join(",");
      }
      const url = `ctrl/leader/listExport?startDate=${params.startDate}&endDate=${params.endDate}&userIds=${params.leaders}&content=${params.content}`;

      const a = document.createElement("a");
      a.style.display = "none";
      a.setAttribute("target", "_blank");
      a.href = IDM.url.getWebPath(url);
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
    },
    /**
     * 新增
     */
    handleAdd() {
      IDM.layer.open({
        type: 2,
        title: ["单位领导活动", "font-size:18px;"],
        area: ["1200px", "90%"],
        content: IDM.url.getWebPath(
          "ctrl/formControl/sysForm?moduleId=230707104025XyvXLw0OS2fq4YSag9r&formId=230707104026StmXGrEk5KQkiQQnytf"
        ),
        success: (layero, index) => {
          top.close = () => {
            IDM.layer.close(index);
            this.sendHeadParams();
          };
        },
        end: () => {
          this.sendHeadParams();
        },
      });
    },
    /**
     * 发布
     */
    handlePublic() {
      IDM.layer.confirm('确认发布？', {icon: 3, title:'提示'}, (index)=>{
        IDM.http
        .get("/ctrl/leaderScheduleApi/batchPush", {
          startDate:
            this.timeViewType === "day" ? this.curDate : this.weekList[0].date,
          endDate:
            this.timeViewType === "day"
              ? this.curDate
              : this.weekList[this.weekList.length - 1].date,
        })
        .done((d) => {
          if (d.code == "200") {
            IDM.message.success("发布成功");
            this.sendHeadParams();
          } else {
            IDM.message.warning("发布失败");
          }
        })
        .error((response) => {
          console.log("请求失败", response);
          IDM.message.warning("发布失败");
        })
        .always((res) => {});
        
        IDM.layer.close(index);
      });
    },
    /**
     * 请求领导列表
     */
    getLeaderList() {
      if((!this.propData.showFilterContent) || !this.propData.showLeaderFilter) {
        return
      }
      IDM.http .get("/ctrl/scheduleEducation/queryLeaderByUnit")
        .done((d) => {
          if (d.code == "200" && d.data) {
            this.leaderList = d.data;
          }
        }).error((response) => {
          console.log("领导请求失败", response);
          this.leaderList = [];
        }).always((res) => {});
    },
    getDepartList() {
      if((!this.propData.showFilterContent) || !this.propData.showDepartFilter) {
        return
      }
      IDM.http .get("/ctrl/scheduleEducation/queryDeptByUnit")
        .done((d) => {
          if (d.code == "200" && d.data) {
            this.departList = d.data;
          }
        }).error((response) => {
          console.log("领导请求失败", response);
          this.leaderList = [];
        }).always((res) => {});
    },
    /**
     * 设置按钮
     */
    handleSetting() {
      let that = this;
      //组件内调用
      const controlSetPanelId = IDM.broadcast.openControlSetPanel({
        //如果要想打开IDM内置的控制中心，则此处url必须为空。
        url: IDM.url.getContextWebUrl(
          "p1000/idm/index.html#/preview/230625182026UjkhYa6n1x36dkUpPIw"
        ),
        param: {
          marketModuleId: this.moduleObject.comId,
          pageId: IDM.broadcast.pageModule.id,
          packageid: this.moduleObject.packageid,
        },
        showTop: true,
        success: (res) => {},
        yes: (res) => {},
        reset: (res) => {},
        other: (res) => {
          console.log("执行other");
          this.$emit("updateSetting");
        },
      });
      // top.closeAgendaSettingPanel = () => {
      //   console.log("执行closeAgendaSettingPanel");
      //   this.$emit("updateSetting");
      //   IDM.broadcast.closeControlSetPanel(controlSetPanelId);
      // };
    },
    /**
     * 向父组件发送参数
     */
    sendHeadParams() {
      const params = { };
      if( this.propData.calendarType == 'week' ) {
        params.dates = this.weekList.map((item) => item.date).join(",");
        if(this.selected_leader && this.selected_leader.length) {
          params.leaderId = this.selected_leader.join(",");
        }
        params.deptId = this.selected_depart;
      } else if ( this.propData.calendarType == 'month' ) {
        params['month'] = this.curYearAndMonth;
      } else {
        params['day'] = this.curDate;
      }
      this.$emit("updateHeadParams", params);
    },
    getPreMonth() {
      var arr = this.curYearAndMonth.split("-");
      var year = arr[0]; //获取当前日期的年份
      var month = arr[1]; //获取当前日期的月份
  
      var year2 = year;
      var month2 = parseInt(month) - 1;
      if (month2 == 0) {
          //1月的上一月是前一年的12月
          year2 = parseInt(year2) - 1;
          month2 = 12;
      }
  
      if (month2 < 10) {
          //10月之前都需要补0
          month2 = "0" + month2;
      }
      var preMonth = year2 + "-" + month2;
      return preMonth;
    },
    getNextMonth() {
      var arr = this.curYearAndMonth.split("-");
      var year = arr[0]; //获取当前日期的年份
      var month = arr[1]; //获取当前日期的月份
      var day = arr[2]; //获取当前日期的日
      
      var year2 = year;
      var month2 = parseInt(month) + 1;
      if (month2 == 13) {
          //12月的下月是下年的1月
          year2 = parseInt(year2) + 1;
          month2 = 1;
      }
      if (month2 < 10) {
          //10月之前都需要补0
          month2 = "0" + month2;
      }
  
      var nextMonth = year2 + "-" + month2;
      return nextMonth;
    },
    /**
     * 新增领导
     */
    handleLeaderAdd() {
      var opts = {
        codeType: "action",
        title: "选择用户",
        multiple: true,
        type: "codeselect",
        async: true,
        codeValue: "userinfo/usernoselect?type=allUser",
        callback: (text, ids, dataList) => {
          //点击确认后事件
          console.log(text, ids, dataList);
          this.sendHeadParams();
        },
      };
      top.openCodeWindow = window;
      top.openCodeOpts = opts;
      top.openCodeIndex = top.layer.open({
        type: 2,
        area: ["890px", "646px"],
        fixed: false,
        title: "",
        content: IDM.url.getContextWebUrl("ctrl/code/select/view"),
      });
    },
    /**
     * 初始化时间数据
     */
    initTime(today) {
      // 天数据
      this.curDate = today.format("YYYY-MM-DD");
      this.curMonthAndDay = today.format("MM月DD日");
      this.curYearAndMonth = today.format("YYYY-MM");
      // 周数据
      const weekStart = today.startOf("isoWeek");
      this.weekList = [];
      for (var i = 0; i <= 6; i++) {
        const day = moment(weekStart).add(i, "days");
        this.weekList.push({
          date: day.format("YYYY-MM-DD"),
          monthAndDay: day.format("MM月DD日"),
        });
      }
      this.weeksInYear = weekStart.isoWeeks();
      this.weekStart = weekStart.format("YYYY-MM-DD");
    },
    /**
     * 日历切换
     */
    calendarToggle(type) {
      this.date_picker = '';
      this.week_picker = '';
      this.month_picker = '';
      if (type === "left") {
        if (this.propData.calendarType == "day") {
          this.initTime(moment(this.curDate, "YYYY-MM-DD").subtract(1, "day"));
        } else if (this.propData.calendarType == 'week') {
          this.initTime( moment(this.weekStart, "YYYY-MM-DD").subtract(1, "isoWeek") );
        } else {
          this.curYearAndMonth = this.getPreMonth()
        }
      } else {
        if (this.propData.calendarType == "day") {
          this.initTime(moment(this.curDate, "YYYY-MM-DD").subtract(-1, "day"));
        } else if (this.propData.calendarType == 'week') {
          this.initTime( moment(this.weekStart, "YYYY-MM-DD").subtract(-1, "isoWeek") );
        } else {
          this.curYearAndMonth = this.getNextMonth()
        }
      }
      this.sendHeadParams();
    },
  },
};
</script>
<style scoped lang="scss">
.agenda-header-main {
  font-size: 16px;
  color: #333333;

  .agenda-header-main-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 16px;
    color: #333333;
    font-weight: 500;
    border-bottom: 1px solid rgba(238, 238, 238, 1);
    user-select: none;
    height: 50px;

    .top-tit {
      width: 150px;
      display: flex;
      align-items: center;
      .top-tit-icon {
        font-size: 28px;
        color: #0086d9;

        .svg-icon {
          margin-right: 18px;
        }
      }
    }

    .top-calendar {
      display: flex;
      .calendar-arrow {
        color: #0086D9;
        font-size: 20px;
        display: flex;
        justify-content: center;
        align-items: center;
        cursor: pointer;
        margin: 0 16px;
      }
      .calendar-container {
        display: flex;
        align-items: center;
        .calendar-container-day, .calendar-container-week {
          color: #0086D9;
          font-weight: 400;

          span:nth-child(2) {
            color: #333;
            margin-left: 16px;
          }
        }
        .calendar-btn{
          margin-left: 0;
        }
      }

      .calendar-btn {
        display: inline-block;
        cursor: pointer;
        border: 1px solid rgba(201, 201, 201, 1);
        border-radius: 2px;
        line-height: 26px;
        padding: 0 10px;
        margin-left: 12px;
        font-size: 12px;
        cursor: pointer;
        // position: absolute;
        // right: -46px;
        // top: -2px;
      }
    }

    .top-view {
      width: 150px;
    }
  }

  .agenda-header-main-operation {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 16px 0;
    user-select: none;

    .operation-btn {
      display: inline-block;
      cursor: pointer;
      border: 1px solid rgba(201, 201, 201, 1);
      border-radius: 2px;
      line-height: 30px;
      padding: 0 20px;
      margin-left: 12px;
      font-size: 12px;
      cursor: pointer;

      &.primary {
        background: #0086d9;
        border-color: #0086d9;
        color: #fff;
      }
    }
    .operation-leader {
      display: flex;
      font-size: 14px;
      align-items: center;
      flex: 1;
      padding-left: 16px;

      .leader-container {
        display: flex;

        .leader-item {
          display: flex;
          flex-direction: column;
          align-items: center;
          width: 52px;
          &.checked {
            .leader-item-photh {
              position: relative;

              .leader-checked {
                position: absolute;
                top: -10px;
                right: -10px;
                color: #0086D9;
                font-size: 12px;
              }
              img {
                border: #0086D9 1px solid;
                border-radius: 4px;
              }
            }
          }
          &.hidePhoto {
            width: auto;
            .leader-item-photh {
              display: none;
            }
            span {
              padding: 2px 12px;
              background-color: #eee;
              border-radius: 2px;
              margin-right: 8px;
              border: 1px solid transparent;
            }

            &.checked {
              span {
                border: 1px solid rgba(0, 134, 217, 1);
                color: #0086D9;
              }
            }
          }
          .leader-item-photh {
            width: 28px;
            height: 28px;
            border-radius: 4px;
            cursor: pointer;
            margin-bottom: 4px;

            img {
              width: 100%;
              height: 100%;
              vertical-align: baseline;
              border: transparent 1px solid;
              object-fit: cover;
            }
            .avatar-empty {
              width: 100%;
              height: 100%;
              background: #0086d9;
              text-align: center;
              color: #fff;
              font-size: 12px;
              line-height: 28px;
              border-radius: 4px;
            }
          }

          span {
            display: inline-block;
            white-space: nowrap;
            text-align: center;
          }
        }
      }
    }

    .operation-setting {
      font-size: 18px;
      color: #666666;
      margin-left: 24px;
      cursor: pointer;
      .svg-icon {
        vertical-align: -0.24em;
      }
    }
    .operation-search{
      .form_list{
        margin-right: 15px;
        &:last-child{
          margin-right: 0;
        }
        .label{
          font-size: 14px;
        }
      }
    }
  }
}
</style>
