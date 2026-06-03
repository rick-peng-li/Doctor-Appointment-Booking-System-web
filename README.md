# 医生预约系统 (Doctor Appointment Booking System)

> **项目仓库地址**: `git@github.com:example/Doctor-Appointment-Booking-System-web.git`

## 项目简介

这是一个基于 MERN 技术栈构建的医生预约系统，旨在为患者提供便捷的在线预约服务，同时为管理员和医生提供高效的管理平台。

### 主要功能

- **患者端**: 浏览医生列表、预约挂号、查看预约记录、在线支付
- **医生端**: 查看预约、管理日程、更新个人信息
- **管理员端**: 管理医生、管理预约、查看统计数据

## 技术架构

### 前端技术栈

| 模块 | 技术 | 版本 | 说明 |
|------|------|------|------|
| 框架 | React | ^19.1.0 | 用户界面构建 |
| 构建工具 | Vite | ^6.3.5 | 快速开发构建工具 |
| 路由 | React Router | ^7.6.0 | 单页应用路由管理 |
| 样式 | TailwindCSS | ^3.4.17 | CSS 框架 |
| 图标 | SVG | - | 自定义图标资源 |
| HTTP 客户端 | Axios | ^1.11.0 | 网络请求 |
| 通知 | React Toastify | ^11.0.5 | 消息提示组件 |

### 后端技术栈

| 模块 | 技术 | 版本 | 说明 |
|------|------|------|------|
| 框架 | Express | ^5.1.0 | Node.js Web 框架 |
| 数据库 | MongoDB | ^8.16.0 | NoSQL 数据库 |
| ORM | Mongoose | ^8.16.0 | MongoDB ODM |
| 认证 | JWT | ^9.0.2 | 身份验证 |
| 加密 | Bcrypt | ^6.0.0 | 密码加密 |
| 文件上传 | Multer | ^2.0.1 | 文件上传处理 |
| 图片存储 | Cloudinary | ^2.6.1 | 云图片存储 |
| 支付 | Razorpay | ^2.9.6 | 在线支付集成 |

## 项目结构

```
Doctor-Appointment-Booking-System-web/
├── frontend/           # 患者前端
│   ├── public/         # 静态资源
│   ├── src/
│   │   ├── assets/     # 图片和图标资源
│   │   ├── components/ # 公共组件
│   │   ├── context/    # React Context 状态管理
│   │   └── pages/      # 页面组件
│   └── package.json
├── admin/              # 管理员后台
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   └── pages/
│   └── package.json
├── backend/            # 后端 API
│   ├── config/         # 配置文件
│   ├── controllers/    # 控制器
│   ├── middlewares/    # 中间件
│   ├── models/         # 数据模型
│   ├── routes/         # 路由
│   └── server.js       # 入口文件
└── README.md
```

## 快速开始

### 环境要求

- Node.js >= 18.x
- MongoDB >= 6.x
- npm >= 9.x

### 安装步骤

1. **克隆项目**

```bash
git clone git@github.com:example/Doctor-Appointment-Booking-System-web.git
cd Doctor-Appointment-Booking-System-web
```

2. **安装依赖**

分别安装三个模块的依赖：

```bash
# 安装后端依赖
cd backend
npm install

# 安装前端依赖
cd ../frontend
npm install

# 安装管理员后台依赖
cd ../admin
npm install
```

### 配置环境变量

在每个模块的 `.env` 文件中配置环境变量：

**backend/.env**
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/doctor-appointment
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_SECRET=your_razorpay_secret
```

**frontend/.env** 和 **admin/.env**
```env
VITE_API_URL=http://localhost:5000/api
```

### 启动项目

1. **启动 MongoDB**

确保本地 MongoDB 服务已启动。

2. **启动后端服务**

```bash
cd backend
npm run server  # 使用 nodemon 开发模式
# 或
npm start       # 生产模式
```

3. **启动前端**

打开新终端：
```bash
cd frontend
npm run dev
```

4. **启动管理员后台**

打开新终端：
```bash
cd admin
npm run dev
```

### 访问地址

| 模块 | 地址 |
|------|------|
| 患者前端 | http://localhost:5173 |
| 管理员后台 | http://localhost:5174 |
| 后端 API | http://localhost:5000 |

## API 接口

### 用户相关

- `POST /api/user/register` - 用户注册
- `POST /api/user/login` - 用户登录
- `GET /api/user/profile` - 获取用户信息

### 医生相关

- `GET /api/doctor/doctors` - 获取医生列表
- `GET /api/doctor/:id` - 获取医生详情
- `POST /api/doctor/appointment` - 预约医生

### 预约相关

- `GET /api/user/appointments` - 获取用户预约
- `POST /api/user/appointment` - 创建预约
- `PUT /api/user/appointment/:id` - 更新预约状态

## 数据库模型

### User (用户)
- name, email, password, phone, role

### Doctor (医生)
- name, email, password, speciality, experience, fees, image, status

### Appointment (预约)
- userId, doctorId, date, time, status, payment

## 开发说明

### 代码规范

- 使用 ESLint 进行代码检查
- 遵循 Airbnb JavaScript 编码规范

### 提交规范

```
feat: 添加新功能
fix: 修复 bug
docs: 更新文档
style: 代码格式调整
refactor: 重构代码
test: 添加测试
chore: 构建/工具相关
```

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！