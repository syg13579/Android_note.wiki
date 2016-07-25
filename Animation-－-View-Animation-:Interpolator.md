Interpolator属性是Animation类的一个XML属性,alpha、scale、rotate、translate、set都有这个属性
Interpolator的系统值有下面几个：
* @android:anim/accelerate_decelerate_interpolator - AccelerateDecelerateInterpolator   在动画开始与介绍的地方速率改变比较慢，在中间的时候加速
* @android:anim/accelerate_interpolator - AccelerateInterpolator                     在动画开始的地方速率改变比较慢，然后开始加速
* @android:anim/anticipate_interpolator - AnticipateInterpolator                      开始的时候向后然后向前甩
* @android:anim/anticipate_overshoot_interpolator - AnticipateOvershootInterpolator     开始的时候向后然后向前甩一定值后返回最后的值
* @android:anim/bounce_interpolator - BounceInterpolator                          动画结束的时候弹起
* @android:anim/cycle_interpolator - CycleInterpolator                             动画循环播放特定的次数，速率改变沿着正弦曲线
* @android:anim/decelerate_interpolator - DecelerateInterpolator                    在动画开始的地方快然后慢
* @android:anim/linear_interpolator - LinearInterpolator                            以常量速率改变
* @android:anim/overshoot_interpolator - OvershootInterpolator                      向前甩一定值后再回到原来位置