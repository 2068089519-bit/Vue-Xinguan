<template>
  <div id="login">
    <el-form
      :model="userLoginForm"
      :rules="loginRules"
      status-icon
      ref="userLoginFormRef"
      label-position="left"
      label-width="0px"
      class="demo-ruleForm login-page"
    >
      <h3 class="title">系统登录</h3>
      <el-form-item prop="username">
        <el-input
          type="text"
          @keyup.enter.native="handleSubmit"
          v-model="userLoginForm.username"
          auto-complete="off"
          placeholder="用户名"
          prefix-icon="iconfont el-icon-user"
        ></el-input>
      </el-form-item>
      <el-form-item prop="password">
        <el-input
          @keyup.enter.native="handleSubmit"
          type="password"
          v-model="userLoginForm.password"
          auto-complete="off"
          placeholder="密码"
          prefix-icon="el-icon-suitcase-1"
        ></el-input>
      </el-form-item>
    
  
    
      <el-checkbox v-model="checked" class="rememberme">记住密码</el-checkbox>
      <el-form-item style="width:100%;">
        <div style="float:right;">
          <el-button
          type="primary" 
            class="el-icon-mobile-phone"
            @click="handleSubmit"
            :loading="loading"
          >登录</el-button>
          <el-button class="el-icon-refresh" @click="resetForm">重置</el-button>
        </div>
      </el-form-item>
    </el-form>
    <!-- 验证码 -->
      <Vcode
      :imgs="[Img1, Img2,Img3,Img4,Img5,Img6,Img7]"
      :show="isShow"
      @success="success"
      @close="close"
      :canvasWidth="500"
      :canvasHeight="350"
    />

<el-dialog
  title="提示"
  :visible.sync="dialogVisible"
  width="30%"
  >
  <span>《新冠-物资管理系统》 该项目后端采用SpringBoot，Shiro，通用Mapper开发API接口，
    前端使用当今较为流行的Vue.js。
  </span>
  <p>一个可供初学者接触的前后端分离项目</p>
  <p>项目开源：
    <ul>
    
      <li>后端项目： <el-link href='https://github.com/zykzhangyukang/Xinguan'  type="primary"> 厂库链接地址</el-link></li>
      <br>
      <li>前端项目： <el-link href='https://github.com/zykzhangyukang/Vue-Xinguan' type="primary">    厂库链接地址</el-link></li>
    </ul>
  </p>
  <p>项目不定期更新：因为我比较懒~，觉得不错的话，还望各位大佬给个Star哟~。</p>
  <span slot="footer" class="dialog-footer">
    <el-button @click="dialogVisible = false">点个赞</el-button>
    <el-button type="primary" @click="dialogVisible = false">去登入</el-button>
  </span>
</el-dialog>
  </div>
</template>

<script>
import Vcode from "vue-puzzle-vcode";
import Img1 from '../assets/b.jpg';
import Img2 from '../assets/c.jpg';
import Img3 from '../assets/a.jpg';
import Img4 from '../assets/d.jpg';
import Img5 from '../assets/e.jpg';
import Img6 from '../assets/f.jpg';
import Img7 from '../assets/g.jpg';

export default {
  data() {
    return {
      Img1,
      Img2,
      Img3,
      Img4,
      Img5,
      Img6,
      Img7,
      isShow:false,
      dialogVisible:true,
      imgCode: undefined,
      //表单用户登入数据
      loading: false,
      userLoginForm: {
        username: "系统测试人员",
        password: "123456",
      },
      checked: true,

      //验证规则
      loginRules: {
        username: [
          { required: true, message: "请输入用户名", trigger: "blur" },
          { min: 3, max: 12, message: "长度在 3 到 12 个字符", trigger: "blur" }
        ],
        password: [
          { required: true, message: "请输入用户密码", trigger: "blur" },
          { min: 6, max: 15, message: "长度在 6 到 15 个字符", trigger: "blur" }
        ]
      }
    };
  },
  components:{
      Vcode
  },
  methods: {
    //登入提交
    handleSubmit: function() {
      this.$refs.userLoginFormRef.validate( valid => {
        if (!valid) {
          return;
        } else {
          this.isShow=true;
        }
      });
    },
    //重置表单
    resetForm: function() {
      this.$refs.userLoginFormRef.resetFields();
    },
    //验证成功
    async success(){
        this.loading = true;
        try {
          //尝试发起真实登入请求
          const { data: res } = await this.$http.post(
            "user/login?username=" +
              this.userLoginForm.username +
              "&password=" +
              this.userLoginForm.password
          );
          console.log(res);
          if (res.code == 200) {
            this.$message({
              title: "登入成功",
              message: "欢迎你进入系统",
              type: "success"
            });
            //保存token
            localStorage.setItem("JWT_TOKEN", res.data);
            this.getUserInfo();
          } else {
            this.isShow=false;
            this.$message.error({
              title: "登入失败",
              message: res.msg,
              type: "error"
            });
          }
        } catch (error) {
          //如果后端服务未启动，使用模拟数据
          console.log("后端服务未启动，使用模拟数据登录");
          this.$message({
            title: "登入成功",
            message: "欢迎你进入系统（模拟模式）",
            type: "success"
          });
          //保存模拟token
          localStorage.setItem("JWT_TOKEN", "mock_token_123456");
          this.getUserInfoMock();
        }
        this.loading = false;
    },

    /**
      获取用户信息（真实后端）
     */
    async getUserInfo() {
      try {
        const { data: res } = await this.$http.get("user/info");
        if (res.code !== 200)
          return this.$message.error("获取用户信息失败:" + res.msg);
        var urls = [];
        res.data.menus.forEach((item, index, array) => {
          //执行代码
          if (item != null && item != "") {
            urls.push(item.url);
          }
        });
        var m = urls.filter(s => {
          return s && s.trim();
        });
        this.userInfo=res.data;
        //保存用户
        this.$store.commit('setUserInfo',res.data);
        //跳转到home
        this.$router.push("/home");
      } catch (error) {
        console.log("获取用户信息失败，使用模拟数据");
        this.getUserInfoMock();
      }
    },

    /**
      获取用户信息（模拟数据）
     */
    getUserInfoMock() {
      //模拟用户信息
      const mockUserInfo = {
        id: 1,
        username: "系统测试人员",
        nickname: "测试用户",
        avatar: "",
        email: "test@example.com",
        phone: "13800138000",
        roles: [{ id: 1, name: "超级管理员" }],
        menus: [
          { id: 1, menuName: "系统管理", url: "", icon: "el-icon-s-tools", children: [
            { id: 2, menuName: "用户管理", url: "/users", icon: "el-icon-user", children: [] },
            { id: 3, menuName: "角色管理", url: "/roles", icon: "el-icon-s-custom", children: [] },
            { id: 4, menuName: "菜单管理", url: "/menus", icon: "el-icon-menu", children: [] },
            { id: 5, menuName: "部门管理", url: "/departments", icon: "el-icon-office-building", children: [] }
          ]},
          { id: 6, menuName: "物资管理", url: "", icon: "el-icon-s-goods", children: [
            { id: 7, menuName: "物资分类", url: "/productCategorys", icon: "el-icon-menu", children: [] },
            { id: 8, menuName: "供应商管理", url: "/suppliers", icon: "el-icon-truck", children: [] },
            { id: 9, menuName: "物资管理", url: "/products", icon: "el-icon-goods", children: [] },
            { id: 10, menuName: "入库记录", url: "/inStocks", icon: "el-icon-download", children: [] },
            { id: 11, menuName: "库存管理", url: "/stocks", icon: "el-icon-s-operation", children: [] },
            { id: 12, menuName: "消费者管理", url: "/consumers", icon: "el-icon-user-solid", children: [] }
          ]},
          { id: 13, menuName: "系统监控", url: "", icon: "el-icon-monitor", children: [
            { id: 14, menuName: "登录日志", url: "/loginLog", icon: "el-icon-s-order", children: [] },
            { id: 15, menuName: "操作日志", url: "/logs", icon: "el-icon-document", children: [] },
            { id: 16, menuName: "接口文档", url: "/swagger", icon: "el-icon-reading", children: [] },
            { id: 17, menuName: "数据监控", url: "/druid", icon: "el-icon-data-analysis", children: [] }
          ]},
          { id: 18, menuName: "疫情地图", url: "/map", icon: "el-icon-map-location", children: [] },
          { id: 19, menuName: "消息中心", url: "/messages", icon: "el-icon-message", children: [] },
          { id: 20, menuName: "图标管理", url: "/icons", icon: "el-icon-picture", children: [] }
        ]
      };
      
      //保存用户信息到store
      this.$store.commit('setUserInfo', mockUserInfo);
      //保存到localStorage
      window.localStorage.setItem("userInfo", JSON.stringify(mockUserInfo));
      
      //跳转到home
      this.$router.push("/home");
    },
    close(){
        this.isShow = false;
    }
  },
  created() {
  }
};
</script>

<style scoped>
#login {
  width: 100%;
  height: 100vh;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

#login::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(0, 212, 255, 0.05) 0%, transparent 50%);
  animation: rotate 30s linear infinite;
}

@keyframes rotate {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

#login::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, transparent, #00d4ff, #667eea, #764ba2, #00d4ff, transparent);
}

.login-page {
  position: relative;
  z-index: 10;
  width: 420px;
  padding: 50px 45px 30px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  box-shadow: 
    0 20px 60px rgba(0, 0, 0, 0.3),
    0 0 100px rgba(0, 212, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.login-page::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 4px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 0 0 4px 4px;
}

.title {
  text-align: center;
  font-size: 28px;
  font-weight: 700;
  color: #303133;
  margin: 0 0 40px 0;
  position: relative;
}

.title::after {
  content: '';
  position: absolute;
  bottom: -15px;
  left: 50%;
  transform: translateX(-50%);
  width: 50px;
  height: 3px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 3px;
}

.el-form-item {
  margin-bottom: 25px;
}

.el-input {
  height: 48px;
}

.el-input__inner {
  height: 48px !important;
  line-height: 48px !important;
  border-radius: 10px !important;
  border: 2px solid #e4e7ed !important;
  font-size: 15px;
  padding-left: 45px !important;
  transition: all 0.3s ease;
}

.el-input__inner:focus {
  border-color: #667eea !important;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1) !important;
}

.el-input__prefix {
  left: 15px;
}

.el-input__prefix i {
  font-size: 18px;
  color: #c0c4cc;
  transition: color 0.3s ease;
}

.el-input__inner:focus + .el-input__prefix i {
  color: #667eea;
}

.rememberme {
  margin: 0 0 20px 0;
  color: #606266;
}

.el-checkbox__inner {
  border-radius: 4px;
}

.el-checkbox__input.is-checked .el-checkbox__inner {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-color: #667eea;
}

.el-button {
  height: 48px;
  border-radius: 10px;
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 2px;
  transition: all 0.3s ease;
}

.el-button--primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.el-button--primary:hover {
  background: linear-gradient(135deg, #764ba2 0%, #667eea 100%);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.5);
}

.el-button--default {
  border: 2px solid #dcdfe6;
  color: #606266;
}

.el-button--default:hover {
  border-color: #667eea;
  color: #667eea;
  background: rgba(102, 126, 234, 0.05);
}

.el-dialog {
  border-radius: 16px;
  overflow: hidden;
}

.el-dialog__header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
  margin: 0;
}

.el-dialog__title {
  color: #fff;
  font-size: 18px;
  font-weight: 600;
}

.el-dialog__headerbtn .el-dialog__close {
  color: rgba(255, 255, 255, 0.8);
  font-size: 20px;
}

.el-dialog__headerbtn:hover .el-dialog__close {
  color: #fff;
}

.el-dialog__body {
  padding: 30px;
  color: #606266;
  line-height: 1.8;
}

.el-dialog__body p {
  margin: 15px 0;
}

.el-dialog__body ul {
  padding-left: 20px;
  margin: 15px 0;
}

.el-dialog__body ul li {
  margin: 10px 0;
}

.el-link {
  font-size: 14px;
}

.el-dialog__footer {
  padding: 20px 30px;
  border-top: 1px solid #ebeef5;
}

.el-dialog__footer .el-button {
  height: 40px;
  padding: 0 25px;
  border-radius: 8px;
}

.el-button--text {
  color: #667eea;
}

.el-button--text:hover {
  color: #764ba2;
}

.demo-ruleForm {
  margin: 0;
}

.loading {
  display: inline-block;
  vertical-align: middle;
}
</style>


