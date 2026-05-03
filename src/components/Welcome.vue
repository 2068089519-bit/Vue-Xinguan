<template>
  <div id="welcome">
    <el-breadcrumb separator="/" style="padding-left:10px;padding-bottom:10px;font-size:12px;">
      <el-breadcrumb-item :to="{ path: '/home' }">首页</el-breadcrumb-item>
      <el-breadcrumb-item>欢迎</el-breadcrumb-item>
    </el-breadcrumb>
    <el-row :gutter="20">
      <el-col :span="12">
        <div class="grid-content bg-purple-light">
          <el-card class="box-card">
            <div slot="header" class="clearfix">
              <span>用户信息</span>
              <el-button style="float: right;" size="mini" type="primary" @click="goToUserProfile">用户中心</el-button>
            </div>
            <el-tooltip class="item" effect="dark" content="Top Left 提示文字" placement="top-start">
              <el-avatar
                shape="square"
                :size="60"
                :src="userInfo.avatar"
                style="float:left;"
                :key="1"
              ></el-avatar>
            </el-tooltip>
            <div class="right" style="float:right;width:520px;">
              <el-table :data="tableInfo" border height="120">
                <el-table-column prop="username" label="用户账号"></el-table-column>
                <el-table-column prop="nickname" label="用户昵称"></el-table-column>
                <el-table-column prop="department" label="所属部门"></el-table-column>
                <el-table-column fixed="right" prop="roles" label="用户角色" width="150"></el-table-column>
              </el-table>
            </div>
          </el-card>

          <el-row style="margin-top:10px;" :gutter="10">
            <el-card style="height:125px;">
              <el-col :span="6">
                <div class="grid-content bg-purple">
                  <router-link to="/products">
                    <img
                      src="../assets/11.png"
                      alt
                      width="60.8px;"
                      style="margin:0px auto; cursor: pointer;margin-left:20px;"
                    />
                  </router-link>
                  <div style="font-size:12px;margin-top:5px;margin-left:25px;">物资资料</div>
                </div>
              </el-col>
              <el-col :span="6">
                <div class="grid-content bg-purple-light">
                  <router-link to="/stocks">
                    <img
                      src="../assets/22.png"
                      alt
                      width="60.8px;"
                      style="cursor: pointer;margin-left:20px;"
                    />
                  </router-link>
                  <div style="font-size:12px;margin-top:5px;margin-left:25px;">物资库存</div>
                </div>
              </el-col>

              <el-col :span="6">
                <div class="grid-content bg-purple-light">
                  <router-link to="/inStocks">
                    <img
                      src="../assets/44.png"
                      alt
                      width="60.8px;"
                      style="cursor: pointer;margin-left:20px;"
                    />
                  </router-link>

                  <div style="font-size:12px;margin-top:5px;margin-left:25px;">物资入库</div>
                </div>
              </el-col>
              <el-col :span="6">
                <div class="grid-content bg-purple"></div>

                <img
                  src="../assets/33.png"
                  alt
                  width="60.8px;"
                  style="cursor: pointer;margin-left:20px;"
                />
                <div style="font-size:12px;margin-top:5px;margin-left:25px;">物资发放</div>
              </el-col>
            </el-card>
          </el-row>
          <el-card class="box-card" style="margin-top:20px;">
            <div slot="header" class="clearfix">
              <span>系统概览</span>
            </div>
            <div class="text item">
              <div class="block">
                <el-carousel height="200px" :interval="4000" type="card">
                  <el-carousel-item v-for="(item, index) in carouselImages" :key="index">
                    <div class="carousel-container" :style="{ backgroundImage: 'url(' + item.url + ')' }">
                      <div class="carousel-overlay">
                        <h3 class="carousel-title">{{ item.title }}</h3>
                        <p class="carousel-description">{{ item.description }}</p>
                      </div>
                    </div>
                  </el-carousel-item>
                </el-carousel>
              </div>
            </div>
          </el-card>
        </div>
      </el-col>

      <el-col :span="12">
        <div class="grid-content bg-purple">
          <el-card class="box-card">
            <div slot="header" class="clearfix">
              <span>日历</span>
              <el-button style="float: right; padding: 3px 0" type="text">添加日程</el-button>
            </div>
            <div class="text item">
              <el-calendar>
                <!-- 这里使用的是 2.5 slot 语法，对于新项目请使用 2.6 slot 语法-->
                <template slot="dateCell" slot-scope="{date, data}">
                  <p
                    :class="data.isSelected ? 'is-selected' : ''"
                  >{{ data.day.split('-').slice(1).join('-') }} {{ data.isSelected ? '✔️' : ''}}</p>
                </template>
              </el-calendar>
            </div>
          </el-card>
        </div>
      </el-col>
    </el-row>

    <!-- <el-card class="box-card">
           <el-calendar v-model="value"></el-calendar>
    </el-card>-->
  </div>
</template>
<script>
export default {
  data() {
    return {
      value: new Date(),
      userInfo: {},
      tableInfo: [],
      carouselImages: [
        {
          title: '智能物资管理系统',
          description: '高效、安全、智能的物资管理解决方案',
          url: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=modern%20enterprise%20warehouse%20management%20system%20dashboard%20with%20blue%20and%20purple%20gradient%20colors%20showing%20inventory%20charts%20and%20statistics%20professional%20business%20style&image_size=landscape_16_9'
        },
        {
          title: '数据可视化分析',
          description: '实时监控物资流动，智能数据分析',
          url: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=data%20visualization%20dashboard%20with%20colorful%20charts%20graphs%20and%20analytics%20showing%20business%20intelligence%20modern%20tech%20style%20with%20blue%20cyan%20colors&image_size=landscape_16_9'
        },
        {
          title: '疫情物资保障',
          description: '保障医疗物资供应，守护人民健康',
          url: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=medical%20supply%20and%20epidemic%20prevention%20materials%20management%20system%20showing%20masks%20gloves%20medical%20equipment%20organized%20in%20warehouse%20modern%20clean%20design&image_size=landscape_16_9'
        },
        {
          title: '全流程管控',
          description: '从采购到发放，全流程数字化管理',
          url: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=supply%20chain%20and%20logistics%20management%20workflow%20diagram%20with%20arrows%20connecting%20procurement%20storage%20distribution%20modern%20technology%20theme%20with%20gradient%20blue%20colors&image_size=landscape_16_9'
        }
      ]
    };
  },
  methods: {
    goToUserProfile() {
      this.$router.push('/userProfile');
    }
  },
  created() {
    this.userInfo = this.$store.state.userInfo;
    var roles = "";
    if (this.userInfo.roles && this.userInfo.roles.length > 0) {
      this.userInfo.roles.forEach(item => {
        roles += (item.roleName || item.name) + ",";
      });
    }
    this.tableInfo.push({
      username: this.userInfo.username || '系统测试人员',
      nickname: this.userInfo.nickname || '测试用户',
      department: this.userInfo.department || '技术部',
      roles: roles ? roles.substring(0, roles.length - 1) : '超级管理员'
    });
  }
};
</script>

<style scoped>
.carousel-container {
  width: 100%;
  height: 200px;
  background-size: cover;
  background-position: center;
  position: relative;
  border-radius: 8px;
  overflow: hidden;
}

.carousel-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
  padding: 30px 20px 20px 20px;
}

.carousel-title {
  color: #fff;
  font-size: 20px;
  font-weight: 600;
  margin: 0 0 8px 0;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.carousel-description {
  color: rgba(255, 255, 255, 0.9);
  font-size: 14px;
  margin: 0;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
}

.el-carousel__item--card {
  transition: all 0.5s ease;
}

.el-carousel__button {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.5);
}

.el-carousel__button.is-active {
  background: #fff;
}

.box-card {
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  border: none;
}

.el-card__header {
  font-size: 16px;
  font-weight: 600;
  color: #303133;
  border-bottom: 1px solid #ebeef5;
}

.grid-content {
  border-radius: 4px;
  min-height: 36px;
}

.text-item {
  color: #606266;
  font-size: 14px;
}

.block {
  padding: 5px 0;
}

.el-calendar {
  border: none;
}

.el-calendar-table td:hover {
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.1) 0%, rgba(118, 75, 162, 0.1) 100%);
}

.el-calendar-table td.is-selected {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.el-calendar-table td.is-selected .el-calendar-day {
  color: #fff;
}

.is-selected {
  color: #667eea;
  font-weight: 600;
}

.el-avatar {
  border: 3px solid #e4e7ed;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.el-table {
  border-radius: 8px;
  overflow: hidden;
}

.el-table th {
  background: linear-gradient(135deg, #f5f7fa 0%, #eef1f6 100%);
  font-weight: 600;
}

.el-button--mini {
  border-radius: 6px;
}

.el-breadcrumb {
  padding: 10px 0;
}

.el-breadcrumb__item:last-child .el-breadcrumb__inner {
  color: #667eea;
  font-weight: 600;
}
</style>
