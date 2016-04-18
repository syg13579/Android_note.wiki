### snackbar 简介
snackbar 是Android support library 里面新增提供的一个控件，显示屏幕底部的一个条状的提示条，是toast的威力加强版，不单单有提示功能，还有setAction功能，在snackBar上可以设置一个按钮，通过setAction进行设置，api和toast的用法基本相似。。。
### SnackBar的使用方法

                final Snackbar snackbar = Snackbar.make(v,"关闭SnackBar",Snackbar.LENGTH_LONG);
                snackbar.setAction("确定", new View.OnClickListener() {
                    @Override
                    public void onClick(View v) {
                        snackbar.dismiss();
                    }
                });
                snackbar.show();
### SnackBar的注意事项
*  make()方法的第一个参数的view,不能是有一个ScrollView.SnackBar的实现逻辑是往这个View去addView.而ScrollView我们知道,是只能有一个Child的.否则会Exception.
* 如果大家在想把Toast替换成SnackBar.需要注意的是,Toast和SnackBar的区别是,前者是悬浮在所有布局之上的包括键盘,而SnackBar是在View上直接addView的.所以SnackBar.show()的时候,要注意先把Keyboard.hide()了.不然,键盘就会遮住SnackBar.
* 在Android2.3,SnackBar即使用了CoordinatorLayout也是不支持Swipe功能
* 在Android2.3,SnackBar的深色背景颜色和字体颜色相近.可以用SpannableString换一下String的颜色在传给make()方法.