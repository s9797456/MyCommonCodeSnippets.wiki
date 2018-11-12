react-nactive环境安装
    配置jdk，1.8
        配置环境变量
`            JAVA_HOME：`
                `C:\Program Files\Java\jdk1.8.0_181`
            `path：`
                `%JAVA_HOME%\bin;`
                `%JAVA_HOME%\jre\bin;`
    安装Android studio
        配置SDK,NDK
        环境变量
           ` ANDROID_HOME：`
                `C:\Users\Administrator\AppData\Local\Android\Sdk`
    如果使用夜神，或者Genymotion需要配置adb
        环境变量
            `path：`
                `%ANDROID_HOME%\platform-tools;`
                `%ANDROID_HOME%\tools;`
    配置完成后可以直接使用adb创建连接设备
   ` adb connect 127.0.0.1:62001`
    `adb devices`

> 报错时 引用 以下 shell
>
  > react-native init AwesomeProject
  > cd AwesomeProject
   > react-native run-android
   > 启动：react-native run-android安装项目
   > cd android && gradlew clean && cd .. && react-native run-android
> shell end
    
    SplashScreenReactPackage
    
    BarcodeScannerPackage
    
    夜神需要修改IP地址为个人本机IP：8081
    如果安装出错，安装全局插件：rimraf   npm install -g rimraf
    删除 node_modules  ：   rimraf node_modules 
    其他问题处理方式
    npm add react@16.0.0-alpha.12
    npm uninstall react-native
    npm install --save react-native@0.55.4
    npm install --save babel-core@latest babel-loader@latest
    npm uninstall --save babel-preset-react-native
    npm install --save babel-preset-react-native@4.0.0
    
    或者干脆安装靠后版本
    
***
