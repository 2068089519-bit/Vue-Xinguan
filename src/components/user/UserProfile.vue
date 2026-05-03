<template>
  <div id="user-profile">
    <el-breadcrumb separator="/" style="padding-left:10px;padding-bottom:20px;font-size:12px;">
      <el-breadcrumb-item :to="{ path: '/home' }">首页</el-breadcrumb-item>
      <el-breadcrumb-item>用户中心</el-breadcrumb-item>
    </el-breadcrumb>

    <el-row :gutter="20">
      <el-col :span="8">
        <el-card class="box-card profile-card">
          <div slot="header" class="clearfix card-header">
            <span>个人信息</span>
          </div>
          <div class="avatar-container">
            <el-avatar :size="120" :src="userInfo.avatar" class="profile-avatar">
              <i class="el-icon-user" style="font-size: 60px;"></i>
            </el-avatar>
            <div class="avatar-info">
              <h2 class="username">{{ userInfo.username || '系统测试人员' }}</h2>
              <p class="nickname">{{ userInfo.nickname || '测试用户' }}</p>
              <el-tag type="primary" size="medium" class="role-tag">
                {{ userRole }}
              </el-tag>
            </div>
          </div>
          <el-divider></el-divider>
          <div class="info-grid">
            <div class="info-item">
              <i class="el-icon-user"></i>
              <span class="info-label">用户名</span>
              <span class="info-value">{{ userInfo.username || '系统测试人员' }}</span>
            </div>
            <div class="info-item">
              <i class="el-icon-phone"></i>
              <span class="info-label">联系电话</span>
              <span class="info-value">{{ userInfo.phone || '13800138000' }}</span>
            </div>
            <div class="info-item">
              <i class="el-icon-message"></i>
              <span class="info-label">邮箱地址</span>
              <span class="info-value">{{ userInfo.email || 'test@example.com' }}</span>
            </div>
            <div class="info-item">
              <i class="el-icon-office-building"></i>
              <span class="info-label">所属部门</span>
              <span class="info-value">{{ userInfo.department || '技术部' }}</span>
            </div>
          </div>
        </el-card>
      </el-col>

      <el-col :span="16">
        <el-card class="box-card">
          <div slot="header" class="clearfix card-header">
            <span>账号安全</span>
            <el-button style="float: right; padding: 3px 0" type="text">编辑资料</el-button>
          </div>
          <el-row :gutter="20">
            <el-col :span="12">
              <div class="security-item">
                <div class="security-icon">
                  <i class="el-icon-lock"></i>
                </div>
                <div class="security-content">
                  <h4>登录密码</h4>
                  <p>当前密码强度：强</p>
                </div>
                <el-button type="primary" size="small">修改密码</el-button>
              </div>
            </el-col>
            <el-col :span="12">
              <div class="security-item">
                <div class="security-icon phone-icon">
                  <i class="el-icon-mobile-phone"></i>
                </div>
                <div class="security-content">
                  <h4>绑定手机</h4>
                  <p>已绑定：{{ userInfo.phone || '138****8000' }}</p>
                </div>
                <el-button type="primary" size="small">更换手机</el-button>
              </div>
            </el-col>
          </el-row>
          <el-divider></el-divider>
          <el-row :gutter="20">
            <el-col :span="12">
              <div class="security-item">
                <div class="security-icon email-icon">
                  <i class="el-icon-message"></i>
                </div>
                <div class="security-content">
                  <h4>绑定邮箱</h4>
                  <p>已绑定：{{ userInfo.email || 'test@example.com' }}</p>
                </div>
                <el-button type="primary" size="small">更换邮箱</el-button>
              </div>
            </el-col>
            <el-col :span="12">
              <div class="security-item">
                <div class="security-icon question-icon">
                  <i class="el-icon-question"></i>
                </div>
                <div class="security-content">
                  <h4>密保问题</h4>
                  <p>已设置：3个密保问题</p>
                </div>
                <el-button type="primary" size="small">修改密保</el-button>
              </div>
            </el-col>
          </el-row>
        </el-card>

        <el-card class="box-card" style="margin-top: 20px;">
          <div slot="header" class="clearfix card-header">
            <span>登录记录</span>
            <el-button style="float: right; padding: 3px 0" type="text">查看更多</el-button>
          </div>
          <el-table :data="loginRecords" style="width: 100%">
            <el-table-column prop="loginTime" label="登录时间" width="180"></el-table-column>
            <el-table-column prop="ip" label="登录IP" width="150"></el-table-column>
            <el-table-column prop="location" label="登录地点"></el-table-column>
            <el-table-column prop="device" label="设备信息"></el-table-column>
            <el-table-column prop="status" label="状态" width="100">
              <template slot-scope="scope">
                <el-tag v-if="scope.row.status === '成功'" type="success" size="small">成功</el-tag>
                <el-tag v-else type="danger" size="small">失败</el-tag>
              </template>
            </el-table-column>
          </el-table>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script>
export default {
  name: 'UserProfile',
  data() {
    return {
      userInfo: {},
      loginRecords: [
        {
          loginTime: '2026-05-02 14:30:25',
          ip: '192.168.0.114',
          location: '北京市 电信',
          device: 'Windows 10 / Chrome 120.0',
          status: '成功'
        },
        {
          loginTime: '2026-05-01 09:15:30',
          ip: '192.168.0.114',
          location: '北京市 电信',
          device: 'Windows 10 / Chrome 120.0',
          status: '成功'
        },
        {
          loginTime: '2026-04-30 16:45:12',
          ip: '192.168.0.100',
          location: '上海市 联通',
          device: 'MacOS / Safari 17.0',
          status: '成功'
        },
        {
          loginTime: '2026-04-29 10:20:45',
          ip: '10.0.0.5',
          location: '局域网',
          device: 'iOS / Safari',
          status: '成功'
        },
        {
          loginTime: '2026-04-28 20:05:18',
          ip: '192.168.0.114',
          location: '北京市 电信',
          device: 'Windows 10 / Chrome 120.0',
          status: '成功'
        }
      ]
    };
  },
  computed: {
    userRole() {
      if (this.userInfo.roles && this.userInfo.roles.length > 0) {
        const roleNames = this.userInfo.roles.map(role => role.roleName || role.name);
        return roleNames.join(', ');
      }
      return '超级管理员';
    }
  },
  created() {
    this.loadUserInfo();
  },
  methods: {
    loadUserInfo() {
      const storeUserInfo = this.$store.state.userInfo;
      if (storeUserInfo) {
        this.userInfo = storeUserInfo;
        return;
      }
      
      const localStorageUserInfo = window.localStorage.getItem('userInfo');
      if (localStorageUserInfo) {
        try {
          this.userInfo = JSON.parse(localStorageUserInfo);
          return;
        } catch (e) {
          console.error('解析用户信息失败', e);
        }
      }
      
      this.userInfo = {
        id: 1,
        username: '系统测试人员',
        nickname: '测试用户',
        avatar: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=professional%20user%20avatar%20portrait%20minimalist%20blue%20background&image_size=square_hd',
        email: 'test@example.com',
        phone: '13800138000',
        department: '技术部',
        roles: [{ id: 1, name: '超级管理员', roleName: '超级管理员' }]
      };
    }
  }
};
</script>

<style scoped>
#user-profile {
  padding: 0;
}

.profile-card {
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  border: none;
}

.card-header {
  font-size: 16px;
  font-weight: 600;
  color: #303133;
}

.avatar-container {
  text-align: center;
  padding: 20px 0;
}

.profile-avatar {
  border: 4px solid #e4e7ed;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.avatar-info {
  margin-top: 20px;
}

.username {
  font-size: 20px;
  font-weight: 600;
  color: #303133;
  margin: 0 0 5px 0;
}

.nickname {
  font-size: 14px;
  color: #909399;
  margin: 0 0 15px 0;
}

.role-tag {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
}

.info-grid {
  display: grid;
  gap: 20px;
}

.info-item {
  display: flex;
  align-items: center;
  padding: 12px 15px;
  background: #f5f7fa;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.info-item:hover {
  background: #eef1f6;
  transform: translateX(5px);
}

.info-item i {
  font-size: 18px;
  color: #667eea;
  margin-right: 12px;
  width: 24px;
  text-align: center;
}

.info-label {
  font-size: 14px;
  color: #909399;
  width: 80px;
}

.info-value {
  font-size: 14px;
  color: #303133;
  font-weight: 500;
}

.security-item {
  display: flex;
  align-items: center;
  padding: 15px;
  background: #f5f7fa;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.security-item:hover {
  background: #eef1f6;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.security-icon {
  width: 50px;
  height: 50px;
  border-radius: 10px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 15px;
}

.phone-icon {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.email-icon {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
}

.question-icon {
  background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
}

.security-icon i {
  font-size: 24px;
  color: #fff;
}

.security-content {
  flex: 1;
}

.security-content h4 {
  margin: 0 0 5px 0;
  font-size: 15px;
  color: #303133;
  font-weight: 600;
}

.security-content p {
  margin: 0;
  font-size: 13px;
  color: #909399;
}

.box-card {
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  border: none;
}

.el-table {
  border-radius: 8px;
  overflow: hidden;
}

.el-table th {
  background: linear-gradient(135deg, #f5f7fa 0%, #eef1f6 100%);
  font-weight: 600;
  color: #303133;
}

.el-table--striped .el-table__body tr.el-table__row--striped td {
  background: #fafafa;
}
</style>
