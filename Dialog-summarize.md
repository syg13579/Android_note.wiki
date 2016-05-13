### Dialog 简介
看到标题就比较清楚，就是对话框，在屏幕上弹出一个对话框，，例如，一般删除一个文件时，都需要弹出一个对话框，询问用户是否真的要删除该文件

我们讲Dialog,分为两部分，第一部分基础篇，，利用系统自带的Dilog显示，第二部分就是系统提供的Dialog不能满足我们的需求了，需要自定义Dialog.
[Dialog reference](http://developer.android.com/intl/zh-cn/reference/android/app/Dialog.html) [API指南－对话框](http://developer.android.com/intl/zh-cn/guide/topics/ui/dialogs.html) 系统提供了对话框的基础类Dialog,还提供了一个具体的Dialog类，AlertDialog:警告对话框，就我们平常用到的   DatePickerDialog：日期选择器  ProgressDialog：进度条对话框 TimePickerDialog：时间选择器 我们今天主要以AlertDialog为主。
### Dialog的基础用法
AlertDialog在android.app包中，也存在于android.support.v7.app中,在v7包中的Dialog添加了material design的概念，Dialog更加漂亮了，所以我们就用V7包中的Dialog了。

        
        //Dialog一般是通过Builder来进行构建,尽量不要直接new Dialog
        AlertDialog.Builder builder = new AlertDialog.Builder(this);

        //设置title图标  和title
        builder.setIcon(R.mipmap.cheese).setTitle("Androck shii");
        //添加message
        builder.setMessage("这是一个系统的dialog  这是一个系统的dialog  这是一个系统的dialog");

        //设置确定按钮
        builder.setPositiveButton("确定", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                Toast.makeText(getApplicationContext(),"确定",Toast.LENGTH_LONG).show();
            }
        });

        //设置取消按钮
        builder.setNegativeButton("取消", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                Toast.makeText(getApplicationContext(),"取消",Toast.LENGTH_LONG).show();
            }
        });

        builder.setNegativeButton("中间Button", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                Toast.makeText(getApplicationContext(),"中间Button",Toast.LENGTH_LONG).show();
            }
        });
        /*builder.setMultiChoiceItems(mItems, new boolean[]{false, false, false, false, false, false, false, false, false, false, false, false, false}, new DialogInterface.OnMultiChoiceClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which, boolean isChecked) {
                Toast.makeText(getApplicationContext(),"position=="+which+"  isChecked=="+isChecked,Toast.LENGTH_LONG).show();
            }
        });*/
        
        //通过create创建Dialog,,通过show显示Dialog
        builder.create().show();

上面就是显示了一个普通的Dialog,有图标 ，有标题 ，有内容message  有确定按钮，取消按钮 ，中间按钮

下面展示普通类表 单选列表 多选列表 

        //Dialog一般是通过Builder来进行构建,尽量不要直接new Dialog
        AlertDialog.Builder builder = new AlertDialog.Builder(this);

        //设置title图标  和title
        builder.setIcon(R.mipmap.cheese).setTitle("Androck shii");

        //设置确定按钮
        builder.setPositiveButton("确定", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                Toast.makeText(getApplicationContext(),"确定",Toast.LENGTH_LONG).show();
            }
        });

        //设置取消按钮
        builder.setNegativeButton("取消", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                Toast.makeText(getApplicationContext(),"取消",Toast.LENGTH_LONG).show();
            }
        });

        builder.setNegativeButton("中间Button", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                Toast.makeText(getApplicationContext(),"中间Button",Toast.LENGTH_LONG).show();
            }
        });

        //设置普通类表
        builder.setItems(mItems, new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                Toast.makeText(getApplicationContext(),mItems[which],Toast.LENGTH_LONG).show();
            }
        });

        //设置单选按钮  第一个参数:要显示的数组   第二个参数:默认选中的位置 第三个参数:是选中的回调方法
        builder.setSingleChoiceItems(mItems, 0, new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {

            }
        });
        //设置多选按钮  第一个参数:要显示的数组   第二个参数:设置每行的选中情况  第三个参数:是选中的回调方法
        builder.setMultiChoiceItems(mItems, new boolean[]{false, false, false, false, false, false, false, false, false, false, false, false, false}, new DialogInterface.OnMultiChoiceClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which, boolean isChecked) {
                Toast.makeText(getApplicationContext(),"position=="+which+"  isChecked=="+isChecked,Toast.LENGTH_LONG).show();
            }
        });

        //通过create创建Dialog,,通过show显示Dialog
        builder.create().show();


### 自定义Dialog
当系统提供的Dialog不能满足我们自己的需求时就需要自己自定义Dialog

        <style name="dialog" parent="@android:style/Theme.Dialog">
        <item name="android:windowFrame">@null</item>
        <item name="android:windowIsFloating">true</item>
        <item name="android:windowIsTranslucent">false</item>
        <item name="android:windowNoTitle">true</item>
        <item name="android:background">@android:color/transparent</item>
        <item name="android:windowBackground">@null</item>
        <item name="android:backgroundDimEnabled">true</item>
        </style>


        //Dialog要现实的样式
        View contentView = LayoutInflater.from(getApplicationContext()).inflate(
                R.layout.act_dialog, null);
        Dialog dialog = new Dialog(this,R.style.dialog);
        Window window = dialog.getWindow();
        window.setGravity(Gravity.CENTER);
        window.setBackgroundDrawableResource(R.color.transparent);
        window.setContentView(contentView);
        dialog.show();
