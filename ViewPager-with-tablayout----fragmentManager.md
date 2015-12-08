##  ViewPager

ViewPager是support v4包中的一个控件，它能让你左右滑动来实现内容的展示，比如app的开始启动页用viewPager就比较合适，左右翻看照片也可以用viewPager来实现。 每一个ViewPager都需要填充一个PagerAdapter

下面来看一下用ViewPager来实现的APP的开机启动页

首先看XML文件

    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:layout_width="match_parent"
              android:layout_height="match_parent"
              android:orientation="vertical">
    <android.support.v4.view.ViewPager
            android:id="@+id/pager"
            android:layout_width="match_parent"
            android:layout_weight="1"
            android:layout_height="0dp">

    </android.support.v4.view.ViewPager>
    </LinearLayout>

下面来看下代码

        viewPager = (ViewPager) findViewById(R.id.pager);
        views = new ArrayList<View>();

        LinearLayout.LayoutParams mParams = new       LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT,
                LinearLayout.LayoutParams.MATCH_PARENT);

        for (int i = 0; i < pics.length; i++) {
            ImageView iv = new ImageView(this);
            iv.setLayoutParams(mParams);
            iv.setScaleType(ImageView.ScaleType.CENTER_CROP);
            iv.setImageResource(pics[i]);
            views.add(iv);
        }
        adapter = new PicPagerAdapter();
        viewPager.setAdapter(adapter);
        adapter.setViews(views);

其实就是给ViewPager填充一个adapter

主要看一下adapter的实现

    public class PicPagerAdapter extends PagerAdapter {
    private List<View> viewContainer = new ArrayList<View>();


    public PicPagerAdapter() {
        super();
    }

    public PicPagerAdapter(List<View> viewContainer) {
        if (viewContainer != null)
            this.viewContainer = viewContainer;
    }

    public void setViews(List<View> viewContainer) {
        if (viewContainer != null) {
            this.viewContainer = viewContainer;
            notifyDataSetChanged();
        }
    }

    @Override
    public int getCount() {
        return viewContainer.size();
    }

    @Override
    public boolean isViewFromObject(View view, Object object) {
        return view == object;
    }

    @Override
    public Object instantiateItem(ViewGroup container, int position) {
        container.addView(viewContainer.get(position));
        return viewContainer.get(position);
    }

    @Override
    public void destroyItem(ViewGroup container, int position, Object object) {
        container.removeView(viewContainer.get(position));
    }

    @Override
    public CharSequence getPageTitle(int position) {
        return "";
    }
    }