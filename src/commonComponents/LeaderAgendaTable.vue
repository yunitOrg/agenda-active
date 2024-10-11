<template>
  <div class="LeaderActiveEdit_app" :id="id" :class="propData.showFilterContent ? '' : 'LeaderActiveEdit_app_no_filter' ">
    <div class="table">
      <div class="table_header flex_between">
        <div v-for="(item,index) in header_list" :key="index" class="cell">
          {{ item.name }}
        </div>
      </div>
      <div v-if="data_list_table && data_list_table.length" class="table_body">
        <vue-scroll :ops="scrollOps">
          <div v-for="(item,index) in data_list_table" :key="index" class="row table_body_row flex_between">
            <template v-for="(item1,index1) in header_list" >
              <!-- 未排期不区分上下午 -->
              <div v-if="!(item.date == '未排期' && item1.name=='下午')"  class="cell" :key="index1">
                <div class="day_active_block" v-if="item1.key == 'date'">
                  <div>{{ week_number[index] }}</div>
                  <div v-if="today == item[item1.key]" style="color: red;">{{ item[item1.key]  }} <br> (今天)</div>
                  <div v-else>{{ item[item1.key] }}</div>
                </div>
                <div  v-else class="agenda_block">
                  <div @click="handleClickAgendaItem(item2)" v-for="(item2,index2) in item[item1.key]" class="agenda_item" :key="index2">
                    <span v-if="propData.agendaType != 'person'" class="leader pointer">
                      {{ `${item2.ld_text}${item2.ld_text && propData.agendaType == 'depart' && item2.cxry ? ',' : ''}${propData.agendaType == 'depart' && item2.cxry ? item2.cxry : ''}` }}
                    </span>
                    <span class="content pointer" :class="getItemStatus(item2)">{{ item2.bt }}</span>
                    <span v-if="item2.time && item.date != '未排期'" class="time pointer" :class="getItemStatus(item2)">({{ item2.time }})</span>
                    <SvgIcon @click.native.stop="deleteAgenda(item2)" v-if="propData.showDeleteIcon" icon-class="delete"></SvgIcon>
                  </div>
                  <div v-if="item.date != '未排期'" @click="addAgendaItem(item,item1)" class="agenda_item_add">
                    <SvgIcon icon-class="add"></SvgIcon>
                  </div>
                </div>
              </div>
            </template>
          </div>
        </vue-scroll>
      </div>
      <div class="empty_blcok" v-else>
        <a-empty description="暂无数据" />
      </div>

    </div>
  </div>
</template>
<script>
import moment from 'moment';
import SvgIcon from '../icons/SvgIcon.vue';

import mixins from "@/mixins/index.js";
export default {
  name: "LeaderAgendaTable",
  mixins: [mixins],
  components: {
    SvgIcon
  },
  props: {
    propData: {
      type: Object,
      default() {
        return {};
      },
    },
    moduleObject: {
      type: Object,
      default() {
        return {};
      },
    },
    data_list_table: {
      type: Array,
      default() {
        return []
      }
    },
    remark: {
      type: Array,
      default: () => []
    }
  },
  watch: {
    propData: {
      handler: function () {
        this.convertAttrToStyleObject();
      },
      immediate: true,
      deep: true,
    }
  },
  data() {
    return {
      id: IDM.UUID(),
      header_list: [
        {
          name: '日期',
          key: 'date'
        },
        {
          name: '上午',
          key: 'am'
        },
        {
          name: '下午',
          key: 'pm'
        }
      ],
      week_number: ['星期一','星期二','星期三','星期四','星期五','星期六','星期日'],
      today:moment().format("YYYY-MM-DD")
    };
  },
  created() {
  },
  methods: {
    addAgendaItem(item,item1) {
      console.log(item);
      console.log(item1);
      let dayType, dateStart, dateEnd;
      if(item1.key == 'am') {
        dayType = '1';
        dateStart = item.date + ' ' + '09:00';
        dateEnd = item.date + ' ' + '09:30'
      } else {
        dayType = '2';
        dateStart = item.date + ' ' + '13:30';
        dateEnd = item.date + ' ' + '14:00'
      }
      this.$emit('handleAddData',{
        dayType,
        dateStart,
        dateEnd
      })
    },
    getItemStatus(item) {
      if(item.jjcd == 1) {
        return 'important'
      } else if (item.jjcd== 2) {
        return 'repeat'
      } else {
        return ''
      }
    },
    handleClickAgendaItem(item) {
      this.propData.agendaClickFunction && this.propData.agendaClickFunction.length && IDM.invokeCustomFunctions.apply(this,[this.propData.agendaClickFunction,{
        item: item,
        _this: this
      }])
    },
    deleteAgenda(item) {
      let that = this;
      this.$confirm({
        title: '提示',
        content: '删除此日程，是否确认？',
        okText: '是',
        okType: 'danger',
        cancelText: '否',
        onOk() {
          that.$emit('handleDeleteData',item)
        },
        onCancel() {
          console.log('Cancel');
        },
      });
    },
    convertAttrToStyleObject() {
      var styleObject = {};
      var styleObjectHeader = {};
      var styleObjectCell = {};
      var styleObjectBody = {};
      var styleObjectBodyRow = {};
      if ( this.propData.stripe && this.propData.bgColorStripe && this.propData.bgColorStripe.hex8 ) {
        styleObjectBodyRow["background-color"] = this.propData.bgColorStripe.hex8;
      }
      console.log('styleObjectBodyRow',styleObjectBodyRow);
      for (const key in this.propData) {
        if (this.propData.hasOwnProperty.call(this.propData, key)) {
          const element = this.propData[key];
          if (!element && element !== false && element != 0) {
            continue;
          }
          switch (key) {
            case "heightTableHeader":
              styleObjectHeader["height"] = element;
              styleObjectHeader["line-height"] = element;
              styleObjectCell["height"] = element;
              styleObjectCell["line-height"] = element;
              break;
            case "bgColorTableHeader":
              if (element && element.hex8) {
                styleObjectHeader["background-color"] = element.hex8;
              }
              break;
            case "maxHeightTableBody":
              styleObjectBody["max-height"] = element;
              break;
            case "heightTable":
              styleObject["height"] = element;
              break;
          }
        }
      }
      window.IDM.setStyleToPageHead(
        this.id + " .table",
        styleObject
      );
      window.IDM.setStyleToPageHead(
        this.id + " .table .table_header",
        styleObjectHeader
      );
      window.IDM.setStyleToPageHead(
        this.id +
          " .table .table_header .cell",
        styleObjectCell
      );
      window.IDM.setStyleToPageHead(
        this.id + " .table .table_body",
        styleObjectBody
      );
      window.IDM.setStyleToPageHead( this.id + " .table .table_body .row:nth-child(2n)", styleObjectBodyRow );
    },
    getStyleDataCancel(item) {
      var styleObject = {};
      if (item.state == 3) {
        styleObject["text-decoration"] = "line-through";
      }
      return styleObject;
    },
  },
};
</script>
<style lang="scss" scoped>
.LeaderActiveEdit_app {
  height: calc(100% - 120px);
  padding-bottom: 25px;
  .week_table{
    .table_body_row{
      background: #FFFCF2;
    }
  }
  .table {
    height: 100%;
    .table_header {
      // height: 48px;
      padding-right: 8px;
      text-align: center;
      background: #f9fcfe;
      border-top: 1px solid rgba(230, 230, 230, 1);
      border-right: 1px solid rgba(230, 230, 230, 1);
      border-bottom: 1px solid rgba(230, 230, 230, 1);
      .cell {
        width: 100%;
        height: 48px;
        line-height: 48px;
        flex-grow: 2;
        flex-shrink: 1;
        box-sizing: border-box;
        font-size: 16px;
        color: #333333;
        letter-spacing: 0;
        font-weight: 500;
        border-left: 1px solid rgba(230, 230, 230, 1);
        overflow: hidden;
        &:nth-child(1) {
          width: 152px;
          flex-grow: 0;
          flex-shrink: 0;
        }
      }
    }
    .table_body {
      height: calc(100% - 48px);
      .table_body_row {
        padding-right: 8px;
        align-items: stretch;
        border-bottom: 1px solid rgba(230, 230, 230, 1);
        border-right: 1px solid rgba(230, 230, 230, 1);
        .cell {
          width: 100%;
          position: relative;
          flex-grow: 2;
          flex-shrink: 1;
          box-sizing: border-box;
          padding: 12px 12px 12px 12px;
          word-break: break-all;
          font-size: 14px;
          border-left: 1px solid rgba(230, 230, 230, 1);
          &:nth-child(1) {
            width: 152px;
            flex-grow: 0;
            flex-shrink: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            text-align: center;
          }
          .agenda_block{
            .agenda_item{
              margin-bottom: 3px;
              &:last-child{
                margin-bottom: 0;
              }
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
              .repeat{
                color: #E30000;
              }
              .svg-icon{
                margin-left: 30px;
                cursor: pointer;
              }
            }
          }
          .agenda_item_add{
            position: absolute;
            cursor: pointer;
            right: 5px;
            bottom: 5px;
          }
        }
      }
      .note{
        .cell{
          &:nth-child(1){
            background: gainsboro;
          }
        }
      }
    }
  }
  .empty_blcok{
    padding: 100px 0;
    border: 1px solid #e6e6e6;
    border-top: none;
  }
}
.LeaderActiveEdit_app_no_filter{
  height: calc(100% - 80px);
  margin-top: 30px;
}
</style>