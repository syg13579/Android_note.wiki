### 什么是PopupWindow?
PopupWindow是显示一个特定的展示框在屏幕上，且没有遮罩，类似于Dialog,起到提示的作用的。。。
### PopupWindow 和 Dialog的区别
最明显的区别有两点吧，，第一：PopupWindow可以指定具体的显示位置，，而Dialog不行，Dialog只能通过设置gravity，显示在屏幕的顶部，中心部，或者底部。第二：Dialog显示的时候，周围有遮罩和阴影，PopupWindow没有。
### PopupWindow的基本用法
        public PopupWindow();
        public PopupWindow(View contentView)
        public PopupWindow(int width, int height)
        public PopupWindow(View contentView, int width, int height)


        * @param contentView the popup's content
        * @param width the popup's width
        * @param height the popup's height
        * @param focusable true if the popup can be focused, false otherwise
        public PopupWindow(View contentView, int width, int height, boolean focusable)

构造方法有5种，其实你通过看代码，最后都回归到了第五种，，看看第五个构造方法的参数，，contentView是指popopWindow要显示的视图内容，
width是指设置popupWindow的宽度，，height是指要设置PopupWindow的高度。。focusable是指该PopupWindow是否要获取焦点。



        View contentView = LayoutInflater.from(getApplicationContext()).inflate(
                R.layout.act_popup_window, null);

        final PopupWindow popupWindow = new PopupWindow(contentView, LinearLayout.LayoutParams.WRAP_CONTENT, LinearLayout.LayoutParams.WRAP_CONTENT);

        TextView report = (TextView) contentView.findViewById(R.id.report);
        report.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (popupWindow.isShowing())
                    popupWindow.dismiss();
            }
        });

        /*
        * 设置popupWindow是否可点击,主要的内容就是指popupWindow以及它的子视图能否触发触摸事件....
        * */
        popupWindow.setTouchable(true);

        /*
        * 设置是否获取焦点,,如果popupWindow中有editText,如果没有设置的话,,该editText就获取不到焦点...
        * */
        popupWindow.setFocusable(true);

        /*
        * 下面两个方法主要是为了点击popupWindow以外的地方和返回键的时候,popupWindow能够消失...
        * */
        popupWindow.setOutsideTouchable(true);
        popupWindow.setBackgroundDrawable(new ColorDrawable(0x00000000));

        /*
        * 设置popupWindow显示的位置,以及显示该popupWindow
        * 设置popupWindow显示在view视图的下方
        * */
        popupWindow.showAsDropDown(view);

        /*
        * 这个方法也是显示popupWindow用的,它主要让popopWindow显示在父视图中,通过gravity,设置显示在父视图的位置....
        * */
        //public void showAtLocation(View parent, int gravity, int x, int y)

        /*
        * 设置popupWindow的显示动画
        * */
        //popupWindow.setAnimationStyle(R.style);

### 常用函数讲解
        popupWindow.setOutsideTouchable(true);
        popupWindow.setBackgroundDrawable(new ColorDrawable(0x00000000));

主要讲解的就是上面的两个函数，，上面两个函数基本上是配套使用的，主要目的就是当用户点击popupWindow以外的区域时popupWindow可以消失。。。
但从上面的函数名上貌似是只设置第一个方法就可以了，，但并不行，，所以具体我们需要看源码，，，
        public void setOutsideTouchable(boolean touchable) {
            //是否可点击的变量
            mOutsideTouchable = touchable;
        }
        
        public void setBackgroundDrawable(Drawable background) {
            //popupWindow背景色的变量
            mBackground = background;
通过源码可以看出，上面两个方法是给全局变量赋值用的，
下面看显示方法
        public void showAsDropDown(View anchor, int xoff, int yoff, int gravity) {
            if (isShowing() || mContentView == null) {
                return;
            }

            TransitionManager.endTransitions(mDecorView);

            registerForScrollChanged(anchor, xoff, yoff, gravity);

            mIsShowing = true;
            mIsDropdown = true;

            final WindowManager.LayoutParams p = createPopupLayoutParams(anchor.getWindowToken());
            //准备布局
            preparePopup(p);

            final boolean aboveAnchor = findDropDownPosition(anchor, p, xoff, yoff, gravity);
            updateAboveAnchor(aboveAnchor);

            //显示
            invokePopup(p);
        }
但我看最新源码，貌似不写setBackgroundDrawable方法，也能点击外部消失。。。。