# 军事情报分析系统 (Military Intelligence Analysis System)

基于 Vue3 + Cesium 的 3D 军事情报分析应用

## 功能特性

- 🌍 **3D 地球可视化**: 使用 Cesium 实现高性能的 3D 地球渲染
- 📍 **情报标记**: 在地图上添加、编辑、删除军事情报标记
- 🎯 **多类型支持**: 支持部队、装备、设施、活动等多种情报类型
- 🔍 **快速定位**: 点击情报项自动飞向目标位置
- 📊 **图层管理**: 可切换显示不同类型的情报图层
- 📱 **响应式设计**: 适配不同屏幕尺寸

## 技术栈

- **前端框架**: Vue 3 (Composition API)
- **3D 引擎**: Cesium
- **构建工具**: Vite
- **样式**: CSS3 ( Scoped Styles)

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

访问 http://localhost:3000

### 生产构建

```bash
npm run build
```

构建产物在 `dist` 目录

### 预览生产版本

```bash
npm run preview
```

## 项目结构

```
military-intel-app/
├── public/
│   └── cesium/          # Cesium 静态资源
├── src/
│   ├── App.vue          # 主应用组件
│   ├── main.js          # 应用入口
│   └── assets/          # 静态资源
├── index.html           # HTML 模板
├── vite.config.js       # Vite 配置
└── package.json         # 项目配置
```

## 主要功能说明

### 1. 情报管理
- 左侧面板显示所有情报列表
- 支持按类型筛选（部队、装备、设施、活动）
- 点击情报项可在地图上定位

### 2. 地图操作
- 支持旋转、缩放、倾斜等 3D 操作
- 点击地图上的标记可查看详细信息
- 底部状态栏实时显示当前位置和高度

### 3. 添加情报
- 点击右上角"+ 添加"按钮
- 填写情报信息（标题、类型、坐标、描述）
- 提交后自动在地图上显示

### 4. 图层控制
- 顶部工具栏可切换显示/隐藏不同类型的情报
- 支持批量管理图层的可见性

## 自定义配置

### Cesium Token

如需使用 Cesium Ion 服务，请在 `src/App.vue` 中配置:

```javascript
Cesium.Ion.defaultAccessToken = 'YOUR_ACCESS_TOKEN'
```

### 默认视图

修改 `initCesium()` 函数中的相机参数可更改初始视图位置。

## 注意事项

1. 本应用为演示项目，数据存储在内存中，刷新后会丢失
2. 生产环境请对接后端 API 实现数据持久化
3. 建议使用现代浏览器（Chrome、Firefox、Edge 等）

## License

MIT
