<template>
  <el-container class="home-container">
    <!--头部-->
    <el-header>
      <div class="header-left">
        <span style="margin-left:20px;">
          <img
            src="../assets/ilogo.png"
            width="250px;"
            style="margin-left:-10px;"
            height="100%;"
            alt
            srcset
          />
        </span>
      </div>

      <div class="header-center">
        <router-link to="/druid" class="nav-btn">
          <i class="el-icon-data-analysis"></i>
          <span>数据监控</span>
        </router-link>
      </div>

      <div class="header-right">
        <el-dropdown>
          <div class="block">
            <el-avatar :size="50" :src="this.userInfo.avatar" style="cursor: pointer;"></el-avatar>
          </div>

          <el-dropdown-menu slot="dropdown" trigger="click">
            <el-dropdown-item>
              <span type="danger" @click="logout">退出登入</span>
            </el-dropdown-item>
          </el-dropdown-menu>
        </el-dropdown>
      </div>
    </el-header>
    <!--主体-->
    <el-container style="height: 500px;">
      <!--菜单-->
      <el-aside :width="isOpen==true?'64px':'200px'">
        <div class="toggle-btn" @click="toggleMenu">|||</div>
        <el-menu
          class="el-menu-vertical-demo"
          :collapse="isOpen"
          :router="true"
          :default-active="activePath"
          background-color="#303030"
          :collapse-transition="false"
          text-color="rgba(255,255,255,0.7)"
          unique-opened
        >
          <Menu :menuList="this.menuList"></Menu>
        </el-menu>
      </el-aside>
      <!--右边主体-->
      <el-main v-loading="loading">
        <router-view></router-view>
      </el-main>
    </el-container>
  </el-container>
</template>

<script>
import Menu from "./menu.vue"; //引进菜单模板

export default {
  data() {
    return {
      loading: true,
      activePath: "", //激活的路径
      isOpen: false,
      menuList: {},
      userInfo: {}
    };
  },
  components: {
    Menu
  },
  methods: {
    /**
     *
     * 退出登入
     */
    async logout() {
      var res = await this.$confirm("此操作将退出系统, 是否继续?", "提示", {
        confirmButtonText: "确定",
        cancelButtonText: "取消",
        type: "warning"
      }).catch(() => {
        this.$message({
          type: "info",
          message: "已取消退出登入"
        });
      });
      if (res == "confirm") {
        window.localStorage.clear();
        this.$router.push("/login");
      }
    },
    /**
      加载菜单数据
     */
    async getMenuList() {
      try {
        const { data: res } = await this.$http.get("user/findMenu");
        if (res.code !== 200)
          return this.$message.error("获取菜单失败:" + res.msg);
        this.menuList = res.data;
      } catch (error) {
        console.log("获取菜单失败，使用模拟数据");
        this.loadMockMenuData();
      }
    },
    /**
      获取用户信息
     */
    async getUserInfo() {
      try {
        const { data: res } = await this.$http.get("user/info");
        if (res.code !== 200) {
          return this.$message.error("获取用户信息失败:" + res.msg);
        } else {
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
          this.userInfo = res.data;
          //保存用户
          window.localStorage.setItem("userInfo", JSON.stringify(res.data));
          this.$store.commit("setUserInfo", res.data);
        }
      } catch (error) {
        console.log("获取用户信息失败，尝试从localStorage或store获取");
        this.loadMockUserData();
      }
    },
    /**
      加载模拟菜单数据
     */
    loadMockMenuData() {
      //尝试从store获取用户信息中的菜单
      const storeUserInfo = this.$store.state.userInfo;
      if (storeUserInfo && storeUserInfo.menus) {
        this.menuList = storeUserInfo.menus;
        return;
      }
      
      //尝试从localStorage获取
      const localStorageUserInfo = window.localStorage.getItem("userInfo");
      if (localStorageUserInfo) {
        try {
          const userInfo = JSON.parse(localStorageUserInfo);
          if (userInfo.menus) {
            this.menuList = userInfo.menus;
            return;
          }
        } catch (e) {
          console.error("解析localStorage用户信息失败", e);
        }
      }
      
      //如果都没有，使用默认模拟菜单数据
      this.menuList = [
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
        { id: 18, menuName: "疫情地图", url: "/map", icon: "el-icon-map-location", children: [] },
        { id: 19, menuName: "消息中心", url: "/messages", icon: "el-icon-message", children: [] }
      ];
    },
    /**
      加载模拟用户数据
     */
    loadMockUserData() {
      //尝试从store获取
      const storeUserInfo = this.$store.state.userInfo;
      if (storeUserInfo) {
        this.userInfo = storeUserInfo;
        return;
      }
      
      //尝试从localStorage获取
      const localStorageUserInfo = window.localStorage.getItem("userInfo");
      if (localStorageUserInfo) {
        try {
          const userInfo = JSON.parse(localStorageUserInfo);
          this.userInfo = userInfo;
          this.$store.commit("setUserInfo", userInfo);
          return;
        } catch (e) {
          console.error("解析localStorage用户信息失败", e);
        }
      }
      
      //如果都没有，使用默认模拟用户数据
      this.userInfo = {
        id: 1,
        username: "系统测试人员",
        nickname: "测试用户",
        avatar: "https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=professional%20user%20avatar%20portrait%20minimalist%20blue%20background&image_size=square_hd",
        email: "test@example.com",
        phone: "13800138000",
        roles: [{ id: 1, name: "超级管理员" }],
        menus: []
      };
      this.$store.commit("setUserInfo", this.userInfo);
    },
    /**
     * 菜单伸缩
     */
    toggleMenu() {
      this.isOpen = !this.isOpen;
    }
  },
  mounted() {
    this.getUserInfo();
  },
  created() {
    this.getMenuList();
    this.activePath = window.sessionStorage.getItem("activePath");
    // if(window.sessionStorage.getItem("activePath")==null){
    //   this.activePath='/welcome';
    // }
    setTimeout(() => {
      this.loading = false;
    }, 500);
  }
};
</script>

<style>
/* 为对应的路由跳转时设置动画效果 */

.el-header {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #fff;
  font-size: 19px;
  padding-left: 0px;
  padding-right: 20px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.3);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  position: relative;
  z-index: 100;
}

.header-left,
.header-center,
.header-right {
  display: flex;
  align-items: center;
}

.header-center {
  flex: 1;
  justify-content: center;
}

.nav-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 20px;
  color: rgba(255, 255, 255, 0.8);
  text-decoration: none;
  font-size: 15px;
  border-radius: 8px;
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.nav-btn:hover {
  color: #00d4ff;
  background: rgba(0, 212, 255, 0.1);
  border-color: rgba(0, 212, 255, 0.3);
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 212, 255, 0.2);
}

.nav-btn i {
  font-size: 18px;
}

.el-header::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.5), transparent);
}

.el-aside {
  background: linear-gradient(180deg, #1a1a2e 0%, #16213e 100%);
  border-right: 1px solid rgba(255, 255, 255, 0.05);
  box-shadow: 2px 0 10px rgba(0, 0, 0, 0.1);
}

.el-menu {
  border-right: none !important;
  background-color: transparent !important;
}

.el-submenu__title,
.el-menu-item {
  color: rgba(255, 255, 255, 0.7) !important;
  transition: all 0.3s ease !important;
}

.el-submenu__title:hover,
.el-menu-item:hover {
  background-color: rgba(0, 212, 255, 0.1) !important;
  color: #00d4ff !important;
}

.el-menu-item.is-active {
  background-color: rgba(0, 212, 255, 0.15) !important;
  color: #00d4ff !important;
  border-right: 3px solid #00d4ff;
}

.el-submenu .el-menu-item {
  background-color: rgba(0, 0, 0, 0.1) !important;
}

.el-submenu .el-menu-item:hover {
  background-color: rgba(0, 212, 255, 0.1) !important;
}

.el-main {
  background: linear-gradient(135deg, #f5f7fa 0%, #e4e8ec 100%);
  padding: 20px;
}

.home-container {
  width: 100%;
  height: 100% !important;
}

.toggle-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-size: 12px;
  line-height: 28px;
  color: #fff;
  text-align: center;
  letter-spacing: 0.2em;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}

.toggle-btn:hover {
  background: linear-gradient(135deg, #764ba2 0%, #667eea 100%);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.el-dropdown {
  cursor: pointer;
}

.el-avatar {
  border: 2px solid rgba(0, 212, 255, 0.5);
  box-shadow: 0 0 10px rgba(0, 212, 255, 0.3);
  transition: all 0.3s ease;
}

.el-avatar:hover {
  border-color: #00d4ff;
  box-shadow: 0 0 20px rgba(0, 212, 255, 0.5);
  transform: scale(1.05);
}

.el-dropdown-menu {
  border: none;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  overflow: hidden;
}

.el-dropdown-menu__item {
  transition: all 0.2s ease;
}

.el-dropdown-menu__item:hover {
  background-color: rgba(0, 212, 255, 0.1) !important;
  color: #00d4ff !important;
}
</style>