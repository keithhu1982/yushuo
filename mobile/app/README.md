# 鱼说移动工作台

使用 Node.js 22.13+ 或 24、npm 11 和 Expo SDK 54。在 mobile/app 下运行以下命令。

```sh
npm ci
npm start
npm run android
npm run ios
npm run web
npm run check
```

启动命令任选一种。Android 本地构建需要 JDK 17 和 Android SDK，iOS 需要完整 Xcode 和 CocoaPods。Expo Go 需匹配 SDK 54。Web 仅用于界面预览，原生能力以安装包为准。单独检查可用 `npm test`、`npm run lint`、`npm run typecheck`。

应用默认打开监听对象。设置中可选跟随系统、浅色、深色。主题偏好保存在设备上。
