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

继承PagerAdapter需要重写父类的几个方法：
* getCount :就是获取要展示的Item的数量
* isViewFromObject 就是viewpager展示的页与我们返回的object是否绑定了一起
* instantiateItem 初始化当前位置上的Item视图 ，可以根据postion直接返回一个View(本例子) ， 也可以解析xml文件（雷同listView的      adpater）
* destroyItem 益处掉当前位置的item
* getPageTitle 每一个pager页需要一个title (再本例中暂时没什么用处)

## ViewPager with Fragment and tabLayout
 
  现在的应用基本上都是每一个主页都有几个Tab ,每一个Tab对应一个fragment,而存放fragment的容器就是用ViewPager来实现，Tab栏我们可以自己写也可以用第三方的框架[Sliding-Tabs-with-PagerSlidingTabStrip](https://github.com/codepath/android_guides/wiki/Sliding-Tabs-with-PagerSlidingTabStrip)，当然google官方也出了一个空间TabLayout ,在support design包中，[Google-Play-Style-Tabs-using-TabLayout](https://github.com/codepath/android_guides/wiki/Google-Play-Style-Tabs-using-TabLayout)  ,我们这个例子中当然使用官方的了。

首先看布局XML文件 注意tabLayout有个属性 app:tabMode="scrollable" 来控制tab栏是可以滑动的还是固定的

    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              xmlns:app="http://schemas.android.com/apk/res-auto"
              android:layout_width="match_parent"
              android:layout_height="match_parent"
              android:orientation="vertical">
    <android.support.design.widget.TabLayout
            android:id="@+id/tab_layout"
            style="@style/MyCustomTabLayout"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            app:tabMode="scrollable"/>


    <com.rock.viewpagerdemo.myviewpager.view.MyViewPager
            android:id="@+id/pager"
            android:layout_width="match_parent"
            android:layout_weight="1"
            android:layout_height="0dp">

    </com.rock.viewpagerdemo.myviewpager.view.MyViewPager>
    </LinearLayout>

就是ViewPager和TabLayout必须放到同一个布局中去。

接下来看代码

    public void initWidget() {
        tabLayout = (TabLayout) findViewById(R.id.tab_layout);
        viewPager = (MyViewPager) findViewById(R.id.pager);
        adapter = new TabFragmentAdapter(getSupportFragmentManager(), getApplicationContext());
        viewPager.setAdapter(adapter);
        tabLayout.setupWithViewPager(viewPager);
        for (int i = 0; i < tabLayout.getTabCount(); i++) {
            TabLayout.Tab tab = tabLayout.getTabAt(i);
            tab.setCustomView(adapter.getTabView(i));
        }
        viewPager.setCurrentItem(1);
        viewPager.setCurrentItem(0);
        viewPager.addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
            @Override
            public void onPageScrolled(int i, float v, int i1) {

            }

            @Override
            public void onPageSelected(int i) {
                Log.e("jjj", "i==" + i);
            }

            @Override
            public void onPageScrollStateChanged(int i) {

            }
        });

    }

代码其实还蛮简单的，有个注意点就是 tabLayout.setupWithViewPager(viewPager); 他让tablayout 和ViewPager关联了起来，还有就是tab的样式了，他可以是简单的文字，也可以是自定义布局，（大部分情况下应该需要自定义布局）.

        for (int i = 0; i < tabLayout.getTabCount(); i++) {
            TabLayout.Tab tab = tabLayout.getTabAt(i);
            tab.setCustomView(adapter.getTabView(i));
        }

就是用它来实现的，给tabLayou的tab重新定义个View就可以了。

看一下adapter的实现：

    public class TabFragmentAdapter extends FragmentPagerAdapter {
    private Context context;

    public TabFragmentAdapter(FragmentManager fragmentManager,Context context){
        super(fragmentManager);
        this.context = context;
    }

    @Override
    public Fragment getItem(int position) {
        switch (position){
            case 0:
                return new FirstFragment();
            case 1:
                return new SecondFragment();
            case 2:
                return new ThirdFragment();
            case 3:
                return new FirstFragment();
            case 4:
                return new SecondFragment();
            case 5:
                return new ThirdFragment();
            case 6:
                return new FirstFragment();
            case 7:
                return new SecondFragment();
            case 8:
                return new ThirdFragment();
            default:
                return null;
        }
    }

    @Override
    public int getCount() {
        return 9;
    }

    @Override
    public CharSequence getPageTitle(int position) {
        return "rock"+position;
    }

    public View getTabView(int position) {
        // Given you have a custom layout in `res/layout/custom_tab.xml` with a TextView and ImageView
        View v = LayoutInflater.from(context).inflate(R.layout.act_tab_view, null);
        return v;
    }
    }

adapter需要继承 FragmentPagerAdapter ,并需要重写几个方法（假如我们重定义了tab的布局多话，getPageTitle这个方法就没什么用了）

下面还需要看一下，TabLayout的style ,比如说我们想要改变tab下划线的颜色 或者改变tab的高度

    <android.support.design.widget.TabLayout
            android:id="@+id/tab_layout"
            style="@style/MyCustomTabLayout"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            app:tabMode="scrollable"/>

style="@style/MyCustomTabLayout" 这个就是用来干这个用的，

直接上style代码就直接：

    <style name="MyCustomTabLayout" parent="Widget.Design.TabLayout">
        <item name="tabIndicatorColor">#000000</item>
    </style>

是不是很清晰了

还有一些其他的style:

    <style name="MyCustomTabLayout" parent="Widget.Design.TabLayout">
        <item name="tabMaxWidth">@dimen/tab_max_width</item>
        <item name="tabIndicatorColor">?attr/colorAccent</item>
        <item name="tabIndicatorHeight">2dp</item>
        <item name="tabPaddingStart">12dp</item>
        <item name="tabPaddingEnd">12dp</item>
        <item name="tabBackground">?attr/selectableItemBackground</item>
        <item name="tabTextAppearance">@style/MyCustomTabTextAppearance</item>
        <item name="tabSelectedTextColor">?android:textColorPrimary</item>
    </style>
    <style name="MyCustomTabTextAppearance" parent="TextAppearance.Design.Tab">
        <item name="android:textSize">14sp</item>
        <item name="android:textColor">?android:textColorSecondary</item>
        <item name="textAllCaps">true</item>
    </style>


