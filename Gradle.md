# Gradle简介

## 什么是gradle
Gradle是一种依赖管理工具，基于Groovy语言，面向Java应用为主，它抛弃了基于XML的各种繁琐配置，取而代之的是一种基于Groovy的内部领域特定（DSL）语言。
## gradle配置文件一览


    buildscript {
    repositories {
    jcenter()
    }
    dependencies {
    classpath 'com.android.tools.build:gradle:1.1.1'
    }
    }

    apply plugin: 'com.android.application'

    repositories {
    maven {
    url "https://github.com/mpush/android-mvn-mpush/raw/master"
    }
    jcenter()
    }

    android {
    compileSdkVersion 22
    buildToolsVersion "22.0.1"

    defaultConfig {
    //        applicationId "com.mrocker.cheese.author" //全部书摘版本
    //        applicationId "com.mrocker.cheese.test" //测试版
    applicationId "com.mrocker.cheese"      //正式版
    minSdkVersion 14
    targetSdkVersion 21
    versionCode 24
    versionName "3.3.2"
    renderscriptTargetApi 21
    renderscriptSupportModeEnabled true

    // dex突破65535的限制
    //        multiDexEnabled true

    //默认渠道包:mrocker
    manifestPlaceholders = [CHANNEL_VALUE: "mrocker"]
    }

    //    compileOptions {
    //        sourceCompatibility JavaVersion.VERSION_1_7
    //        targetCompatibility JavaVe`rsion.VERSION_1_7
    //    }

    lintOptions {//（手动添加）
    abortOnError false//程序在buid的时候，会执行lint检查，有任何的错误或者警告提示，都会终止构建，我们可以将其关掉
    }


    signingConfigs {//(手动添加)
    release {//设置打正式包签名属性
    storeFile file("key/mRocker.KeyStore")
    storePassword "mrocker"
    keyAlias "mrocker"
    keyPassword "mrocker"
    }
    debug {
    storeFile file("key/mRocker.KeyStore")
    storePassword "mrocker"
    keyAlias "mrocker"
    keyPassword "mrocker"
    }
    }

    buildTypes {
    release {
    minifyEnabled true
    shrinkResources true
    proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
    signingConfig signingConfigs.release
    }
    debug {
    minifyEnabled false
    shrinkResources true
    proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
    signingConfig signingConfigs.release
    }
    }

    productFlavors {
    mrocker_官方 {
    //官方
    }
    //        baidu_百度 {
    //            //百度
    //        }
    //        letv_乐视 {
    //            //乐视
    //        }
    //        anroid_安卓市场 {
    //            //安卓市场
    //        }
    //        app360_360手机助手 {
    //            //360手机助手
    //        }
    //        pp_pp助手 {
    //            //pp助手
    //        }
    //        anzhi_安智市场 {
    //            //安智市场
    //        }
    //        wandoujia_豌豆荚 {
    //            //豌豆荚
    //        }
    //        yingyonghui_应用汇 {
    //            //应用汇
    //        }
    //        yingyongbao_应用宝 {
    //            //应用宝
    //        }
    //        mimayi_木蚂蚁市场 {
    //            //木蚂蚁市场
    //        }
    //        youyi_优忆市场 {
    //            //优忆市场
    //        }
    //        jifeng_机锋 {
    //            //机锋
    //        }
    //        wangyi_网易应用中心 {
    //            //网易应用中心
    //        }
    //        nduo_N多市场 {
    //            //N多市场
    //        }
    //        liqu_历趣 {
    //            //历趣
    //        }
    //        xiaomi_小米 {
    //            //小米
    //        }
    //        huawei_华为 {
    //            //华为
    //        }
    //        sanxing_三星 {
    //            //三星
    //        }
    //        leshagndian_乐商店 {
    //            //乐商店
    //        }
    //        meizu_魅族 {
    //            //魅族
    //        }
    //        oppo_oppo应用市场 {
    //            //oppo应用市场
    //        }
    //        wo_沃商店 {
    //            //沃商店
    //        }
    //        yidong_移动商店 {
    //            //移动商店
    //        }
    //        tianyi_天翼空间 {
    //            //天翼空间
    //        }
    //        google_谷歌 {
    //            //谷歌
    //        }
    //        jinli_金立 {
    //            //金立
    //        }
    //        tianyu_天语 {
    //            //天语
    //        }
    //        sougou_搜狗手机助手() {
    //            //搜狗手机助手
    //        }
    //        suning_苏宁商店 {
    //            //苏宁商店
    //        }
    //        yiyou_易优市场 {
    //            //易优市场
    //        }
    //        mogu_蘑菇市场 {
    //            //蘑菇市场
    //        }
    //        anzhuoyuan_安卓园 {
    //            //安卓园
    //        }

    productFlavors.all { flavor ->
    def names = name.split('_')
    flavor.manifestPlaceholders = [CHANNEL_VALUE: names[0]]
    }
    }

    applicationVariants.all { variant ->
    variant.outputs.each { output ->
    if (variant.buildType.name.equals('release')) {
    // APK输出文件名规则：芝士阅读-市场-版本号.apk
    def names = variant.productFlavors[0].name.split('_')
    def releaseApkName = '芝士阅读-' + names[1] + '-v' + android.defaultConfig.versionName + '.apk'
    // appReleaseDir对应local.properties里面定义的路径，再加上日期（格式：201503011230）文件夹
    output.outputFile = new File('release/CheeseReader-v' + android.defaultConfig.versionName, releaseApkName)
    }
    }
    }
    }

    dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.squareup.picasso:picasso:2.5.2'
    compile 'com.android.support:support-v4:22.2.1'
    compile 'com.mrocker.push:mpush:1.9.0'
    compile 'de.greenrobot:eventbus:2.2.1'
    compile 'com.mcxiaoke.volley:library:1.0.13@aar'
    //    compile 'com.loopj.android:android-async-http:1.4.6'
    compile 'com.google.code.gson:gson:2.3'
    //    compile 'com.koushikdutta.ion:ion:2.+'
    //    compile 'com.koushikdutta.async:androidasync:2.+'

    //    compile name: 'volley', ext: 'aar'
    compile 'com.android.support:appcompat-v7:22.2.1'
    compile 'com.android.support:recyclerview-v7:22.2.1'
    compile 'com.android.support:design:22.2.1'
    compile 'com.jakewharton:butterknife:7.0.1'
    compile 'jp.wasabeef:richeditor-android:0.2.0'
    }

    afterEvaluate { project ->
    task releaseDelete(type: Delete) {
    delete('release/CheeseReader-v' + android.defaultConfig.versionName)
    }

    task releaseCheese {
    dependsOn releaseDelete
    releaseDelete.finalizedBy assembleRelease
    }
    }