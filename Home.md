# 前言
本文基于Android T源码梳理了转屏动画的相关流程。  
屏幕旋转动画主要分为以下三个过程：  
1. 屏幕旋转请求处理：当传感器角度发生变化时，用来处理屏幕方向旋转的准备工作：如冻屏、创建ScreenRotationAnimation，通知SystemUI发生方向改变。
2. 更新配置信息：接受SystemUI通知，按照新的方向更新配置信息，将新的config进行派发，并重置一些标志位。
3. 转屏动画的触发：在大刷新中，根据第二阶段设置的标志位，等待所有窗口按照新的方向绘制完成，解冻屏幕，触发转屏动画。

# 横竖屏方向
只有发生方向变化时才会发生转屏动画。系统主要从以下两个方面获取横竖屏：一个是传感器的方向也就是rotation，如果发生了rotation的变化，我们就需要看是否会发生横竖屏变化；二是窗口的方向，如果显示在APP上面的窗口指定了方向，那就取所指定的方向，如锁屏，如果没有就取APP窗口的方向，如果APP窗口没有指定方向就会取传感器的方向。
## 传感器的方向
传感器的方向主要有以下四种：
1. ```ROTATION_0 = 0``` 当前屏幕方向为0度
2. ```ROTATION_90 = 1```逆时针旋转90度
3. ```ROTATION_180 = 2```逆时针旋转180度
4. ```ROTATION_270 = 3```逆时针旋转270度

## 窗口方向
窗口的方向需要通过配置```android.R.attr#screenOrientation ```来进行设置，其主要有以下17种。
1. ```SCREEN_ORIENTATION_UNSET = -2```  应用没有指定screenOrientation，即默认值
2. ```SCREEN_ORIENTATION_UNSPECIFIED = -1```不指定屏幕方向
3. ```SCREEN_ORIENTATION_LANDSCAPE = 0```指定屏幕方向为横屏
4. ```SCREEN_ORIENTATION_PORTRAIT = 1```指定屏幕方向为竖屏
5. ```SCREEN_ORIENTATION_USER = 2```
6. ```SCREEN_ORIENTATION_BEHIND = 3```
7. ```SCREEN_ORIENTATION_SENSOR = 4```
8. ```SCREEN_ORIENTATION_NOSENSOR = 5```
9. ```SCREEN_ORIENTATION_SENSOR_LANDSCAPE = 6```
10. ```SCREEN_ORIENTATION_SENSOR_PORTRAIT = 7```
11. ```SCREEN_ORIENTATION_REVERSE_LANDSCAPE = 8```
12. ```SCREEN_ORIENTATION_REVERSE_PORTRAIT = 9```
13. ```SCREEN_ORIENTATION_FULL_SENSOR = 10```
14. ```SCREEN_ORIENTATION_USER_LANDSCAPE = 11```
15. ```SCREEN_ORIENTATION_USER_PORTRAIT = 12```
16. ```SCREEN_ORIENTATION_FULL_USER = 13```
17. ```SCREEN_ORIENTATION_LOCKED = 14```

# 相关类
下面是旋转动画设计到的相关类，其中主要类包括DisplayRotation、WindowManagerService、DisplayContent以及ScreenRotationAnimation。
DisplayRotation：用来注册传感器监听，当角度发生变化时，通知WMS；同时还会判断是否进行屏幕旋转，并进行相应的准备工作。
WindowManagerService：接收DisplayRotation发送的角度变更，并将新的角度分配给每一个DisplayContent；此外执行冻屏、创建ScreenRotationAnimation的操作。
DisplayContent：接收WMS发送的角度变更信息，并将新的角度分配给DisplayRotation具体处理；此外根据新的方向计算config，并发起config更新。
ScreenRotationAnimation：该类与SurfaceAnimator配合共同完成屏幕旋转过程中的动画控制。
！[节点](%E8%BD%AC%E5%B1%8F%E5%8A%A8%E7%94%BB%E7%B1%BB%E5%9B%BE.png)

# 时序图

# 流程分析
## 屏幕旋转请求处理

当传感器方向确定时都会调用到OrientationListener.onProposedRotationChanged接口，即使当前方向与传进来的rotation相同也会调用。此时传进来的rotation是传感器的方向。
   该方法会根据当前app的orientation的类型来判断是否通知WMS处理方向更新。
   ！[节点](./orientation%E5%88%A4%E6%96%AD.png)
   
``` java
   DisplayRotation.java
   public void onProposedRotationChanged(int rotation) {
            ProtoLog.v(WM_DEBUG_ORIENTATION, "onProposedRotationChanged, rotation=%d", rotation);
            
            if (isRotationChoicePossible(mCurrentAppOrientation)) {
                final boolean isValid = isValidRotationChoice(rotation);
                sendProposedRotationChangeToStatusBarInternal(rotation, isValid);
            } else {
                mService.updateRotation(false /* alwaysSendConfiguration */,
                        false /* forceRelayout */);
            }
        }
```

在WMS.updateRotationUnchecked中会遍历所有的DisplayContent的updateRotationUnchecked处理方向变更，如果方向更改的话会返回true

``` java
    WindowManagerService.java
    private void updateRotationUnchecked(boolean alwaysSendConfiguration, boolean forceRelayout) {
        ProtoLog.v(WM_DEBUG_ORIENTATION, "updateRotationUnchecked:"
                        + " alwaysSendConfiguration=%b forceRelayout=%b",
                alwaysSendConfiguration, forceRelayout);

        Trace.traceBegin(TRACE_TAG_WINDOW_MANAGER, "updateRotation");

        final long origId = Binder.clearCallingIdentity();

        try {
            synchronized (mGlobalLock) {
                boolean layoutNeeded = false;
                final int displayCount = mRoot.mChildren.size();
                //遍历所有的DisplayContent
                for (int i = 0; i < displayCount; ++i) {
                    final DisplayContent displayContent = mRoot.mChildren.get(i);
                    Trace.traceBegin(TRACE_TAG_WINDOW_MANAGER, "updateRotation: display");
                    final boolean rotationChanged = displayContent.updateRotationUnchecked();
                    Trace.traceEnd(TRACE_TAG_WINDOW_MANAGER);
                }
        } finally {
            Binder.restoreCallingIdentity(origId);
            Trace.traceEnd(TRACE_TAG_WINDOW_MANAGER);
        }
    }
```


DisplayContent通过DisplayRotation来处理其具体的方向更新，
该方法中首先根据各种条件来判断是否要发生方向变更：比如现在已经在进行屏幕旋转，存在Fix Rotation 等。
如果以上条件均不满足，则调用rotationForOrientation根据orientation以及传感器角度等信息计算出屏幕将要旋转到的rotation。具体计算过程不做详细分析，感兴趣的可以自行阅读源码。
如果计算出来的rotation与先前的rotation不同，则取消recent动画，并将标志位mWaitingForConfig置为true，该值更新config时会被置为false。
最后针对无缝旋转和普通旋转，分别做相应的准备工作。
``` java
DisplayRotation.java
boolean updateRotationUnchecked(boolean forceUpdate) {
        final int displayId = mDisplayContent.getDisplayId();

        if (!forceUpdate) {
            //如果当前暂停旋转更新则不用处理直接返回false，调用DisplayRotation.pause时mDeferredRotationPauseCount会++
            //调用resume方法时会mDeferredRotationPauseCount--
            if (mDeferredRotationPauseCount > 0) {
                ProtoLog.v(WM_DEBUG_ORIENTATION, "Deferring rotation, rotation is paused.");
                return false;
            }

            //通过判断ScreenRotationAnimation是否为null，来判断当前是否存在旋转动画。
            //获取ScreenRotationAnimation，该值只有在WMS.doStartFreezingDisplay是才会被赋值。
            final ScreenRotationAnimation screenRotationAnimation =
                    mDisplayContent.getRotationAnimation();
            //如果当前存在ScreenRotationAnimation且正在进行动画，则说明有旋转动画正在进行中，此处直接返回不做处理。
            if (screenRotationAnimation != null && screenRotationAnimation.isAnimating()) {
                 ProtoLog.v(WM_DEBUG_ORIENTATION, "Deferring rotation, animation in progress.");
                return false;
            }

            //判断当前是否存在冻屏，即虽然旋转动画已经完成，但是仍然有一段时间屏幕没有解冻，则也需要中止旋转，直接返回
            if (mService.mDisplayFrozen) {
                 ProtoLog.v(WM_DEBUG_ORIENTATION,
                          "Deferring rotation, still finishing previous rotation");
                return false;
            }

            //判断启动的recent activity是否fix rotation，如果fix则推迟
            if (mDisplayContent.mFixedRotationTransitionListener.shouldDeferRotation()) {
                mLastOrientation = SCREEN_ORIENTATION_UNSET;
                return false;
            }
        }
        
        //屏幕不显示则直接返回不处理
        if (!mService.mDisplayEnabled) {
            // No point choosing a rotation if the display is not enabled.
            ProtoLog.v(WM_DEBUG_ORIENTATION, "Deferring rotation, display is not enabled.");
            return false;
        }

        //记录上一次的rotation和orientation
        final int oldRotation = mRotation;
        final int lastOrientation = mLastOrientation;
        //根据orientation计算出当前rotation
        final int rotation = rotationForOrientation(lastOrientation, oldRotation);
        ProtoLog.v(WM_DEBUG_ORIENTATION,
                "Computed rotation=%s (%d) for display id=%d based on lastOrientation=%s (%d) and "
                        + "oldRotation=%s (%d)",
                Surface.rotationToString(rotation), rotation,
                displayId,
                ActivityInfo.screenOrientationToString(lastOrientation), lastOrientation,
                Surface.rotationToString(oldRotation), oldRotation);

        ProtoLog.v(WM_DEBUG_ORIENTATION,
                "Display id=%d selected orientation %s (%d), got rotation %s (%d)", displayId,
                ActivityInfo.screenOrientationToString(lastOrientation), lastOrientation,
                Surface.rotationToString(rotation), rotation);

        //计算后的方向没有改变，则直接返回
        if (oldRotation == rotation) {
            // No change.
            return false;
        }

        //取消掉Recent动画流程
        final RecentsAnimationController recentsAnimationController =
                mService.getRecentsAnimationController();
        if (recentsAnimationController != null) {
            recentsAnimationController.cancelAnimationForDisplayChange();
        }

        ProtoLog.v(WM_DEBUG_ORIENTATION,
                "Display id=%d rotation changed to %d from %d, lastOrientation=%d",
                displayId, rotation, oldRotation, lastOrientation);

        //计算需要旋转的角度，并赋值mWaitingForConfig，该值用于控制应用程序窗口布局，直到我们发送完整的配置
        if (deltaRotation(oldRotation, rotation) != Surface.ROTATION_180) {
            mDisplayContent.mWaitingForConfig = true;
        }

        mRotation = rotation;

        //设置mLayoutNeeded，意味着需要重新布局大刷新
        mDisplayContent.setLayoutNeeded();

        //WMShell相关
        if (mDisplayContent.mTransitionController.isShellTransitionsEnabled()) {
            final boolean wasCollecting = mDisplayContent.mTransitionController.isCollecting();
            final TransitionRequestInfo.DisplayChange change = wasCollecting ? null
                    : new TransitionRequestInfo.DisplayChange(mDisplayContent.getDisplayId(),
                            oldRotation, mRotation);
            mDisplayContent.requestChangeTransitionIfNeeded(
                    ActivityInfo.CONFIG_WINDOW_CONFIGURATION, change);
            if (wasCollecting) {
                startRemoteRotation(oldRotation, mRotation);
            }
            return true;
        }
        
        //赋值mWindowsFreezingScreen表示开启冻屏
        mService.mWindowsFreezingScreen = WINDOWS_FREEZING_SCREENS_ACTIVE;
        //2000MS的冻屏超时
        mService.mH.sendNewMessageDelayed(WindowManagerService.H.WINDOW_FREEZE_TIMEOUT,
                mDisplayContent, WINDOW_FREEZE_TIMEOUT_DURATION);

        //是否开启无缝旋转动画，无缝旋转走prepareSeamlessRotation，正常旋转走prepareNormalRotationAnimation
        if (shouldRotateSeamlessly(oldRotation, rotation, forceUpdate)) {
            //无缝旋转动画不需要冻屏
            prepareSeamlessRotation();
        } else {
            prepareNormalRotationAnimation();
        }

        // 通知WMShell.
        startRemoteRotation(oldRotation, mRotation);

        return true;
    }
```
下面我们分别分析系统如何区分无缝旋转动画以及正常旋转动画的，并分别做了哪些准备工作
### 判断无缝旋转的条件
1. 当应用已经按照Fix Rotation进行启动时，我们不需要冻屏直接进入无缝动画流程。
2. 如果屏幕顶部没有一个全屏的不透明窗口，或者全屏不透明窗口不是焦点窗口，我们要走正常的转屏动画。
3. 顶部全屏不透明窗口没有请求无缝动画或者其正在做动画，我们要走正常的转屏动画。
4. canRotateSeamlessly：如果导航栏不能移动（虚拟导航栏），则不能无缝旋转；对于对调旋转，不能走无缝动画。
5. 如果窗口的bounds和其父窗口的bounds不一致，也不允许无缝旋转。
6. 存在系统警报窗口时不能进行无缝旋转。
7. 如果现在有无缝旋转的窗口，则不能进行无缝旋转。
   根据以上几个条件则可以判断出，当前是走正常的旋转动画，还是走无缝旋转。
``` java
DisplayRotation.java
boolean shouldRotateSeamlessly(int oldRotation, int newRotation, boolean forceUpdate) {
        // 1.
        if (mDisplayContent.hasTopFixedRotationLaunchingApp()) {
            return true;
        }

        //2.
        final WindowState w = mDisplayPolicy.getTopFullscreenOpaqueWindow();
        if (w == null || w != mDisplayContent.mCurrentFocus) {
            return false;
        }


        //3.
        if (w.getAttrs().rotationAnimation != ROTATION_ANIMATION_SEAMLESS || w.isAnimatingLw()) {
            return false;
        }

        //4.
        if (!canRotateSeamlessly(oldRotation, newRotation)) {
            return false;
        }

        //5.
        if (w.mActivityRecord != null && !w.mActivityRecord.matchParentBounds()) {
            return false;
        }

        //6.
        if (mDisplayContent.getDefaultTaskDisplayArea().hasPinnedTask()
                || mDisplayContent.hasAlertWindowSurfaces()) {
            return false;
        }

        // 7.
        if (!forceUpdate && mDisplayContent.getWindow(win -> win.mSeamlesslyRotated) != null) {

            return false;
        }

        return true;
    }
```
### 无缝旋转动画
下面我们看一下为无缝旋转动画，我们要做哪些工作
将标志位mRotatingSeamlessly置为true，该标志位只有在开始无缝旋转到最后一个旋转窗口以新的方向绘制完成期间为true
将标志位mSeamlessRotationCount置为0，该值表示需要无缝旋转的窗口数量
``` java
DisplayRotation.java
    private void prepareSeamlessRotation() {
        mSeamlessRotationCount = 0;
        mRotatingSeamlessly = true;
    }
```

### 正常转屏流程
下面我们再来看看正常的旋转动画，需要做哪些准备工作。
1. 取消掉现有的无缝动画。
2. 获取旋转动画资源Id。
3. 开启冻屏。
   下面分别查看以上三个过程
``` java
DisplayRotation.java
    void prepareNormalRotationAnimation() {
        //1.
        cancelSeamlessRotation();
        //2.
        final RotationAnimationPair anim = selectRotationAnimation();
        //3.
        mService.startFreezingDisplay(anim.mExit, anim.mEnter, mDisplayContent);
    }
```
#### 取消无缝动画
遍历所有正在进行无缝旋转的窗口，finish掉SeamlessRotation，并将每个窗口的无缝旋转标志位mSeamlesslyRotated置为false。
将标志位mSeamlessRotationCount置为0。
将标志位mRotatingSeamlessly置为false，即当前没有无缝旋转动画。
通过DisplayContent.finishAsyncRotationIfPossible，调用AsyncRotationController.completeAll，将那些在无缝动画开始时隐藏的窗口显示出来。
``` java
DisplayRotation.java
    void cancelSeamlessRotation() {
        if (!mRotatingSeamlessly) {
            return;
        }
        mDisplayContent.forAllWindows(w -> {
            if (w.mSeamlesslyRotated) {
                w.cancelSeamlessRotation();
                w.mSeamlesslyRotated = false;
            }
        }, true /* traverseTopToBottom */);
        mSeamlessRotationCount = 0;
        mRotatingSeamlessly = false;
        mDisplayContent.finishAsyncRotationIfPossible();
    }
```
#### 获取旋转动画资源id
加载旋转动画资源的log ` selectRotationAnimation topFullscreen=%s"+ " rotationAnimation=%d forceJumpcut=%b`
如果屏幕息屏或者不可交互，加载直接切换的动画资源Id。
获取当前是全屏不透明的窗口，则根据其animationHint值来确定具体的动画资源id。
``` java
DisplayRotation.java
private RotationAnimationPair selectRotationAnimation() {
        //如果屏幕息屏或者不可交互，则可以直接跳切方向
        final boolean forceJumpcut = (!mDisplayPolicy.isScreenOnFully()
                || !mService.mPolicy.okToAnimate(false /* ignoreScreenOn */)) ;
        final WindowState topFullscreen = mDisplayPolicy.getTopFullscreenOpaqueWindow();
        ProtoLog.i(WM_DEBUG_ANIM, "selectRotationAnimation topFullscreen=%s"
                + " rotationAnimation=%d forceJumpcut=%b",
                topFullscreen,
                topFullscreen == null ? 0 : topFullscreen.getAttrs().rotationAnimation,
                forceJumpcut);
        //加载直接切换的动画资源Id
        if (forceJumpcut) {
            mTmpRotationAnim.mExit = R.anim.rotation_animation_jump_exit;
            mTmpRotationAnim.mEnter = R.anim.rotation_animation_enter;
            return mTmpRotationAnim;
        }
        //根据当前顶部窗口的animationHint来确定动画资源Id
        if (topFullscreen != null) {
            int animationHint = topFullscreen.getRotationAnimationHint();
            if (animationHint < 0 && mDisplayPolicy.isTopLayoutFullscreen()) {
                animationHint = topFullscreen.getAttrs().rotationAnimation;
            }
            switch (animationHint) {
                case ROTATION_ANIMATION_CROSSFADE:
                case ROTATION_ANIMATION_SEAMLESS: // Crossfade is fallback for seamless.
                    mTmpRotationAnim.mExit = R.anim.rotation_animation_xfade_exit;
                    mTmpRotationAnim.mEnter = R.anim.rotation_animation_enter;
                    break;
                case ROTATION_ANIMATION_JUMPCUT:
                    mTmpRotationAnim.mExit = R.anim.rotation_animation_jump_exit;
                    mTmpRotationAnim.mEnter = R.anim.rotation_animation_enter;
                    break;
                case ROTATION_ANIMATION_ROTATE:
                default:
                    mTmpRotationAnim.mExit = mTmpRotationAnim.mEnter = 0;
                    break;
            }
        } else {
            mTmpRotationAnim.mExit = mTmpRotationAnim.mEnter = 0;
        }
        return mTmpRotationAnim;
    }
```
#### 开启冻屏
开启冻屏的log `"startFreezingDisplay display " + displayContent.getDisplayId() `
1. 当前屏幕正在冻屏，或者当前正在进行无缝旋转动画，则不开启冻屏直接返回。
2. 如果当前屏幕不可以正常显示，则无需冻屏，直接返回。
3. 如果以上两点条件都不满足时，则真正的开启冻屏doStartFreezingDisplay。
``` java
WindowManagerService.java
void startFreezingDisplay(int exitAnim, int enterAnim, DisplayContent displayContent) {
        startFreezingDisplay(exitAnim, enterAnim, displayContent,
                ROTATION_UNDEFINED /* overrideOriginalRotation */);
    }

void startFreezingDisplay(int exitAnim, int enterAnim, DisplayContent displayContent,
            int overrideOriginalRotation) {
        //1.
        if (mDisplayFrozen || displayContent.getDisplayRotation().isRotatingSeamlessly()) {
            return;
        }

        //2.
        if (!displayContent.isReady() || !displayContent.getDisplayPolicy().isScreenOnFully()
                || displayContent.getDisplayInfo().state == Display.STATE_OFF
                || !displayContent.okToAnimate()) {
            return;
        }
        Slog.i(TAG, "startFreezingDisplay display " + displayContent.getDisplayId());
        Trace.traceBegin(TRACE_TAG_WINDOW_MANAGER, "WMS.doStartFreezingDisplay");
        //3.
        doStartFreezingDisplay(exitAnim, enterAnim, displayContent, overrideOriginalRotation);
        Trace.traceEnd(TRACE_TAG_WINDOW_MANAGER);
    }
```

真正开启冻屏的log ` startFreezingDisplayLocked: exitAnim=%d enterAnim=%d called by %s",exitAnim, enterAnim, Debug.getCallers(8)`
1. 将冻屏标志为mDisplayFrozen置为true。
2. 冻结input dispatch。
3. 如果mNextAppTransitionRequests不为空，则需要处理过渡动画，
   1. 如果有remote动画，则取消remote动画。
   2. 清空mNextAppTransitionRequests。
   3. 将mAppTransitionState状态设置为APP_STATE_READY。
   4. 通知过渡动画被取消。
4. 通知WindowContainer displayInfo要发生变化。
5. 新建ScreenRotationAnimation，并赋值给mScreenRotationAnimation，此外还借助AsyncRotationController隐藏旋转动画中不重要的窗口
``` java
WindowManagerService.java
private void doStartFreezingDisplay(int exitAnim, int enterAnim, DisplayContent displayContent,
            int overrideOriginalRotation) {
        ProtoLog.d(WM_DEBUG_ORIENTATION,
                            "startFreezingDisplayLocked: exitAnim=%d enterAnim=%d called by %s",
                            exitAnim, enterAnim, Debug.getCallers(8));
        ...
        //1.
        mDisplayFrozen = true;
        mDisplayFreezeTime = SystemClock.elapsedRealtime();
        mLastFinishedFreezeSource = null;

        // {@link mDisplayFrozen} prevents us from freezing on multiple displays at the same time.
        // As a result, we only track the display that has initially froze the screen.
        mFrozenDisplayId = displayContent.getDisplayId();

        //2.
        mInputManagerCallback.freezeInputDispatchingLw();

        //3.
        if (displayContent.mAppTransition.isTransitionSet()) {
            displayContent.mAppTransition.freeze();
        }

        if (PROFILE_ORIENTATION) {
            File file = new File("/data/system/frozen");
            Debug.startMethodTracing(file.toString(), 8 * 1024 * 1024);
        }

        mLatencyTracker.onActionStart(ACTION_ROTATE_SCREEN);

        mExitAnimId = exitAnim;
        mEnterAnimId = enterAnim;

        //4.
        displayContent.updateDisplayInfo();
        final int originalRotation = overrideOriginalRotation != ROTATION_UNDEFINED
                ? overrideOriginalRotation
                : displayContent.getDisplayInfo().rotation;
        //4.
        displayContent.setRotationAnimation(new ScreenRotationAnimation(displayContent,
                originalRotation));
    }
```
做完无缝旋转和普通旋转的准备工作之后，我们继续回看DisplayRotation.updateRotationUnchecked。
此时要执行最后一步startRemoteRotation.
将mIsWaitingForRemoteRotation置为true。
调用实现AIDL接口的onRotationDisplay，mDisplayRotationController是wmshell端DisplayChangeController注册到WMS的，此时回调onRotateDisplay通知方向更改，当wmShell端准备好之后会回调mRemoteRotationCallBack，当 WM 需要知道如何更新任务以响应显示旋转时调用。
800ms后continueRotation
``` java
DisplayRotation.java
private void startRemoteRotation(int fromRotation, int toRotation) {
        if (mService.mDisplayRotationController == null) {
            return;
        }
        //将标志位mIsWaitingForRemoteRotation置为true
        mIsWaitingForRemoteRotation = true;
        try {
            //通知WMShell rotation发生更改
            mService.mDisplayRotationController.onRotateDisplay(mDisplayContent.getDisplayId(),
                    fromRotation, toRotation, mRemoteRotationCallback);
            mService.mH.removeCallbacks(mDisplayRotationHandlerTimeout);
            mService.mH.postDelayed(mDisplayRotationHandlerTimeout, REMOTE_ROTATION_TIMEOUT_MS);
        } catch (RemoteException e) {
            mIsWaitingForRemoteRotation = false;
            return;
        }
    }
```

每个DisplayContent处理完自己的updateRotation，下面我们回到WMS.updateRotationUnchecked中继续查看下面要做的事情。
通知注册了ITaskStackListener的应用方向改变。
``` java
WindowManagerService.java
 private void updateRotationUnchecked(boolean alwaysSendConfiguration, boolean forceRelayout) {
      ...
        try {
            synchronized (mGlobalLock) {
                boolean layoutNeeded = false;
                final int displayCount = mRoot.mChildren.size();
                for (int i = 0; i < displayCount; ++i) {
                    final DisplayContent displayContent = mRoot.mChildren.get(i);
                    Trace.traceBegin(TRACE_TAG_WINDOW_MANAGER, "updateRotation: display");
                    final boolean rotationChanged = displayContent.updateRotationUnchecked();
                    Trace.traceEnd(TRACE_TAG_WINDOW_MANAGER);
                    //通知注册了TaskStackListener的客户端rotation发生改变
                    if (rotationChanged) {
                        mAtmService.getTaskChangeNotificationController()
                                .notifyOnActivityRotation(displayContent.mDisplayId);
                    }
                    ...
        } finally {
            Binder.restoreCallingIdentity(origId);
            Trace.traceEnd(TRACE_TAG_WINDOW_MANAGER);
        }
    }
```
到此系统端对方向旋转的处理便完成了，等待WMShell回调mRemoteRotationCallback中的continueRotateDisplay



## 更新配置信息
下面我们继续查看WMShell端的回调。
无论是无缝旋转还是普通旋转动画，WMShell端回调到WMS之后，便会继续进行cotinueRotation。
``` java
private final IDisplayWindowRotationCallback mRemoteRotationCallback =
            new IDisplayWindowRotationCallback.Stub() {
                @Override
                public void continueRotateDisplay(int targetRotation,
                        WindowContainerTransaction t) {
                   
                    if (mRotatingSeamlessly) {
                        mService.mH.sendMessageAtFrontOfQueue(PooledLambda.obtainMessage(
                                DisplayRotation::continueRotation, DisplayRotation.this,
                                targetRotation, t));
                    } else {
                        mService.mH.sendMessage(PooledLambda.obtainMessage(
                                DisplayRotation::continueRotation, DisplayRotation.this,
                                targetRotation, t));
                    }
                }
            };
```
在DisplayRotation.continueRotation中：
1. 首先检查WMShell传进来的Rotation与系统侧的Rotation是否一致，不一致则直接跳过。
2. 将标志位mIsWaitingForRemoteRotation标志位置为false，该值在回调WMShell时被置为true，WMShell完成回调时，再次置为false。
3. 接下来是开启ShellTransition的处理，此处先不做讨论。
4. 随后通过sendNewConfiguration来更新配置信息。
更新完之后请求大刷新。
``` java
DisplayRotation.java
private void continueRotation(int targetRotation, WindowContainerTransaction t) {
        synchronized (mService.mGlobalLock) {
            // 1.
            if (targetRotation != mRotation || !mIsWaitingForRemoteRotation) {
                // Drop it, this is either coming from an outdated remote rotation; or, we've
                // already moved on.
                return;
            }
            //2.
            mService.mH.removeCallbacks(mDisplayRotationHandlerTimeout);
            mIsWaitingForRemoteRotation = false;

            //3.
            if (mDisplayContent.mTransitionController.isShellTransitionsEnabled()) {
                if (!mDisplayContent.mTransitionController.isCollecting()) {
                    throw new IllegalStateException("Trying to rotate outside a transition");
                }
                mDisplayContent.mTransitionController.collect(mDisplayContent);
                mDisplayContent.mTransitionController.collectForDisplayChange(mDisplayContent,
                        null /* use collecting transition */);
            }
            mService.mAtmService.deferWindowLayout();
            try {
                //4.
                mDisplayContent.sendNewConfiguration();
            } finally {
                mService.mAtmService.continueWindowLayout();
            }
        }
    }
```

在sendNewConfiguration中，更新DisplayConfiguration
首先判断mIsWaitingForRemoteRotation，如果为true，说明还在等WMShell的回调，则直接返回。
其次通过updateDisplayOverrideConfigurationLocked来更新configuration，后面我们重点分析一下该过程。
最后如果congif没有变化，要复归标志位mWaitingForConfig,该标志位在第一阶段DisplayRotation.updateRotationUnchecked中被置为true。
``` java
DisplayContent.java
void sendNewConfiguration() {
        if (!isReady()) {
            return;
        }
        //还在等WMShell回调，直接返回。
        if (mDisplayRotation.isWaitingForRemoteRotation()) {
            return;
        }

        //更新DisplayConfiguration
        final boolean configUpdated = updateDisplayOverrideConfigurationLocked();
        if (configUpdated) {
            return;
        }

        //congif没有变化，单要复归标志位mWaitingForConfig
        if (mWaitingForConfig) {
            mWaitingForConfig = false;
            mWmService.mLastFinishedFreezeSource = "config-unchanged";
            setLayoutNeeded();
            mWmService.mWindowPlacerLocked.performSurfacePlacement();
        }
    }
```

在updateDisplayOverrideConfigurationLocked中：
首先要取消掉Recnet动画。
其次计算configuration。
最后将计算的configuration更新到DisplayContent的config中。
``` java
DisplayContent.java
boolean updateDisplayOverrideConfigurationLocked() {
        //取消掉recent动画
        final RecentsAnimationController recentsAnimationController =
                mWmService.getRecentsAnimationController();
        if (recentsAnimationController != null) {
            recentsAnimationController.cancelAnimationForDisplayChange();
        }

        //计算旋转后的config
        Configuration values = new Configuration();
        computeScreenConfiguration(values);

        mAtmService.mH.sendMessage(PooledLambda.obtainMessage(
                ActivityManagerInternal::updateOomLevelsForDisplay, mAtmService.mAmInternal,
                mDisplayId));

        //将计算好的config更新到DisplayContent的config中
        Settings.System.clearConfiguration(values);
        updateDisplayOverrideConfigurationLocked(values, null /* starting */,
                false /* deferResume */, mAtmService.mTmpUpdateConfigurationResult);
        return mAtmService.mTmpUpdateConfigurationResult.changes != 0;
    }
```

### 计算configuration
1. 更新Configuration之前先根据要旋转的角度，计算出旋转之后的屏幕信息DisplayInfo。
2. 根据DisplayInfo更新配置中的WindowConfiguration。包括Bounds、MaxBounds、WindowingMode等。
3. 调用computeScreenAppConfiguration，计算与app相关的configuration。包括mAppBounds、mRotation、screenWidthDp、screenHeightDp、compatScreenWidthDp、compatScreenHeightDp、mDisplayRotation等。
4. 最后计算navigation、keyboardHidden等信息，此处不在做具体介绍，感兴趣的可以直接阅读源码。
``` java
void computeScreenConfiguration(Configuration config) {
        //1.
        final DisplayInfo displayInfo = updateDisplayAndOrientation(config.uiMode, config);
        final int dw = displayInfo.logicalWidth;
        final int dh = displayInfo.logicalHeight;
        //2.
        mTmpRect.set(0, 0, dw, dh);
        config.windowConfiguration.setBounds(mTmpRect);
        config.windowConfiguration.setMaxBounds(mTmpRect);
        config.windowConfiguration.setWindowingMode(getWindowingMode());
        config.windowConfiguration.setDisplayWindowingMode(getWindowingMode());

        //3.
        computeScreenAppConfiguration(config, dw, dh, displayInfo.rotation, config.uiMode,
                displayInfo.displayCutout);

        //4.
        ...
    }
```

### 更新override configuration
计算完configuration后，就需要将计算的的信息更新到DisplayContent的 configuration中
在updateDisplayOverrideConfigurationLocked中会判断当前Displaycontent类型，针对默认屏幕则将配置信息更新到override configuration和global configuration中；针对非默认屏幕将配置信息更只更新到override configuration。
``` java
DisplayContent.java
 boolean updateDisplayOverrideConfigurationLocked(Configuration values,
            ActivityRecord starting, boolean deferResume,
            ActivityTaskManagerService.UpdateConfigurationResult result) {

        int changes = 0;
        boolean kept = true;

        mAtmService.deferWindowLayout();
        try {
            if (values != null) {
                if (mDisplayId == DEFAULT_DISPLAY) {
                    changes = mAtmService.updateGlobalConfigurationLocked(values,
                            false /* initLocale */, false /* persistent */,
                            UserHandle.USER_NULL /* userId */);
                } else {
                    changes = performDisplayOverrideConfigUpdate(values);
                }
            }
            ...
        } finally {
            mAtmService.continueWindowLayout();
        }
        ...
        return kept;
    }
```
针对默认DisplayContent更新GlobalConfiguration,其主要做了以下事情
更新全局配置信息的log。`Updating global configuration " + "to: %s", values `
1. 获取RootWindowContainer的mFullConfiguration，并将其临时存储到ATMS.mTempConfig.
2. 将屏幕旋转后新计算的Configuration更新到mTempConfig，并将changes记录更新了哪些属性，如果changes为0则代表没有更新，直接返回。
3. applyConfigurationToResources更新进程中的所有资源，以便调用者可以取到最新值。
4. 更新所有进程的Configuration。
5. 将mTempConfig更新到RootWindowContainer
``` java
DisplayContent.java
int updateGlobalConfigurationLocked(@NonNull Configuration values, boolean initLocale,
            boolean persistent, int userId) {
        //获取RootWindowContainer的mFullConfiguration，并将其临时存储到ATMS.mTempConfig.
        mTempConfig.setTo(getGlobalConfiguration());
       
       //将屏幕旋转后新计算的Configuration更新到mTempConfig，并将changes记录更新了哪些属性，如果changes为0则代表没有更新，直接返回
        final int changes = mTempConfig.updateFrom(values);
        if (changes == 0) {
            return 0;
        }
     
        ProtoLog.i(WM_DEBUG_CONFIGURATION, "Updating global configuration "
                + "to: %s", values);
       ...

        // 更新进程中的所有资源，以便调用者可以取到最新值。
        mSystemThread.applyConfigurationToResources(mTempConfig);

        //更新所有进程的configuration
        SparseArray<WindowProcessController> pidMap = mProcessMap.getPidMap();
        for (int i = pidMap.size() - 1; i >= 0; i--) {
            final int pid = pidMap.keyAt(i);
            final WindowProcessController app = pidMap.get(pid);
            ProtoLog.v(WM_DEBUG_CONFIGURATION, "Update process config of %s to new "
                    + "config %s", app.mName, mTempConfig);
            app.onConfigurationChanged(mTempConfig);
        }

        ...

        // 将mTempConfig更新到RootWindowConfiguration
        mRootWindowContainer.onConfigurationChanged(mTempConfig);

        return changes;
    }
```
其中4和5都会调用到ConfigurationContainer.onConfigurationChanged，下面我们结合源码，看一下config到底是如何更新的。
1. 将原始的mResolvedOverrideConfiguration保存到mResolvedTmpConfig作为副本。
2. 调用resolveOverrideConfiguration，该方法有很多类进行了重写，不同类的实现方式不同，但基本都会将mRequestedOverrideConfiguration更新成mResolvedOverrideConfiguration。
3. 将传进来的新的config全部赋值给mFullConfiguration。
4. 根据mResolvedOverrideConfiguration来再次更新mFullConfiguration。
5. 将parent的mMergedOverrideConfiguration设置为mMergedOverrideConfiguration，并根据mResolvedOverrideConfiguration来更新mMergedOverrideConfiguration，随用调用所有child的onMergedOverrideConfigurationChanged。
6. 如果当前mResolvedOverrideConfiguration与其副本mResolvedTmpConfig不一致，则说明mResolvedOverrideConfiguration被更新了，此时需要调用所有listener的onRequestedOverrideConfigurationChanged通知变更，监听者收到通知后，基本会将mResolvedOverrideConfiguration更新到mRequestedOverrideConfiguration。
7. 调用所有listener的onMergedOverrideConfigurationChanged通知mMergedOverrideConfiguration发生变更，监听者也基本会将mMergedOverrideConfiguration更新到mRequestedOverrideConfiguration。
8. 最后会将更新后的mFullConfiguration，派发给所有的child，调用child的onConfigurationChanged。如果当前是RootWindowContainer且其child为默认Display时，不会调用onConfigurationChanged，而是performDisplayOverrideConfigUpdate。
以上过程会涉及到四种config：
mRequestedOverrideConfiguration:存放着要config要变更的属性值
mResolvedOverrideConfiguration:在onConfigurationChanged时将requestConfig的值更新到该对象中。
mFullConfiguration:将传入的newParentConfig与resolveConfig合并更新到fullConfig，我们在系统侧调用config时便是调用的fullConfig。
mMergedOverrideConfiguration:获取parent的mergedConfig和当前的resolveConfig合并更新到当前的mergeConfig。
``` java
ConfigurationContainer.java
public void onConfigurationChanged(Configuration newParentConfig) {
        //1.将原始的mResolvedOverrideConfiguration保存到mResolvedTmpConfig作为副本。
        mResolvedTmpConfig.setTo(mResolvedOverrideConfiguration);
        //2.调用resolveOverrideConfiguration，该方法有很多类进行了重写，不同类的实现方式不同，但基本都会将mRequestedOverrideConfiguration替换成mResolvedOverrideConfiguration。
        resolveOverrideConfiguration(newParentConfig);
        //3. 将传进来的新的config全部赋值给mFullConfiguration。
        mFullConfiguration.setTo(newParentConfig);
        //4. 根据mResolvedOverrideConfiguration来再次更新mFullConfiguration。
        mFullConfiguration.windowConfiguration.unsetAlwaysOnTop();
        mFullConfiguration.updateFrom(mResolvedOverrideConfiguration);
        //5.将parent的mMergedOverrideConfiguration设置为mMergedOverrideConfiguration，并根据mResolvedOverrideConfiguration来更新mMergedOverrideConfiguration，
        //随用调用所有child的onMergedOverrideConfigurationChanged。
        onMergedOverrideConfigurationChanged();
        //6.通知mResolvedOverrideConfiguration更新
        if (!mResolvedTmpConfig.equals(mResolvedOverrideConfiguration)) {
            for (int i = mChangeListeners.size() - 1; i >= 0; --i) {
                mChangeListeners.get(i).onRequestedOverrideConfigurationChanged(
                        mResolvedOverrideConfiguration);
            }
        }
        //7.通知mMergedOverrideConfiguration更新
        for (int i = mChangeListeners.size() - 1; i >= 0; --i) {
            mChangeListeners.get(i).onMergedOverrideConfigurationChanged(
                    mMergedOverrideConfiguration);
        }
        //8.将mFullConfiguration，派发给所有的child
        for (int i = getChildCount() - 1; i >= 0; --i) {
            dispatchConfigurationToChild(getChildAt(i), mFullConfiguration);
        }
    }
```
在DisplayContent.performDisplayOverrideConfigUpdate中:
1. 将mRequestedOverrideConfiguration和RootWindowContainer派发的config更新到mTmpConfig中.
2. 如果有配置更新，即changs不等于0，则调用onRequestedOverrideConfigurationChanged，该方法主要作用是将更新后的mTmpConfig重新赋值给mRequestedOverrideConfiguration，但是不同container对该方法进行了重写，比如DisplayContent，其会比较mRequestedOverrideConfiguration更新前后的rotation，如果不同会调用applyRotationAndFinishFixedRotation，下面我们继续分析该方法。
3. 如果开启ShellTransition会请求start a transition。
``` java
DisplayContent.java
int performDisplayOverrideConfigUpdate(Configuration values) {
        //1.
        mTempConfig.setTo(getRequestedOverrideConfiguration());
        final int changes = mTempConfig.updateFrom(values);
        //2.
        if (changes != 0) {
            Slog.i(TAG, "Override config changes=" + Integer.toHexString(changes) + " "
                    + mTempConfig + " for displayId=" + mDisplayId);
            onRequestedOverrideConfigurationChanged(mTempConfig);
           ...

           //3.
            if (isReady() && mTransitionController.isShellTransitionsEnabled()) {
                requestChangeTransitionIfNeeded(changes, null /* displayChange */);
            }
        }
        return changes;
    }
```

在DisplayContent.applyRotationAndFinishFixedRotation中：
正如方法命名一样，如果有FixRotation则将其取消，并applyRotation。如果没有，则直接applyRotation。
``` java
DisplayContent.java
    private void applyRotationAndFinishFixedRotation(int oldRotation, int newRotation) {
        final WindowToken rotatedLaunchingApp = mFixedRotationLaunchingApp;
        if (rotatedLaunchingApp == null) {
            applyRotation(oldRotation, newRotation);
            return;
        }

        rotatedLaunchingApp.finishFixedRotationTransform(
                () -> applyRotation(oldRotation, newRotation));
        setFixedRotationLaunchingAppUnchecked(null);
    }
```
在applyRotation中：
1. 将要变更的rotation保存到mRotationHistory中，并将mOrientationListener中的mCurrentRotation设置为rotation。
2. 判断是否存在shellTransition以及rotateSeamlessly无缝旋转。
3. 如果没有无缝旋转的话，获取我们在prepareNormalRotationAnimation创建的ScreenRotationAnimation。
4. 根据新的rotation更新mDisplayInfo中的信息。
5. 如果ScreenRotationAnimation不为空，且存在截图mScreenshotLayer时，根据新的rotation计算变换矩阵，并应用于截图，最后将其show出来。
6. 遍历所有窗口，针对无缝动画的窗口新建SeamlessRotator。
7. 遍历所有窗口，针对普通旋转动画的窗口将mOrientationChanging设置为true，当方向改变并且此窗口尚未针对新方向更新时为true，更新完之后为false；将mReportOrientationChanged置为true，当需要向客户端报告方向更改以重新布局时为true。
``` java
DisplayContent.java
private void applyRotation(final int oldRotation, final int rotation) {
        //1.
        mDisplayRotation.applyCurrentRotation(rotation);
        //2.
        final boolean shellTransitions = mTransitionController.getTransitionPlayer() != null;
        final boolean rotateSeamlessly =
                mDisplayRotation.isRotatingSeamlessly() && !shellTransitions;
        final Transaction transaction =
                shellTransitions ? getSyncTransaction() : getPendingTransaction();
        //3.
        ScreenRotationAnimation screenRotationAnimation = rotateSeamlessly
                ? null : getRotationAnimation();
        //4.
        updateDisplayAndOrientation(getConfiguration().uiMode, null /* outConfig */);

        //5.
        if (screenRotationAnimation != null && screenRotationAnimation.hasScreenshot()) {
            screenRotationAnimation.setRotation(transaction, rotation);
        }

        //6.
        if (!shellTransitions) {
            forAllWindows(w -> {
                w.seamlesslyRotateIfAllowed(transaction, oldRotation, rotation, rotateSeamlessly);
            }, true /* traverseTopToBottom */);
            mPinnedTaskController.startSeamlessRotationIfNeeded(transaction, oldRotation, rotation);
        }

        mWmService.mDisplayManagerInternal.performTraversal(transaction);
        scheduleAnimation();

        //7.
        forAllWindows(w -> {
            if (!w.mHasSurface) return;
            if (!rotateSeamlessly) {
                ProtoLog.v(WM_DEBUG_ORIENTATION, "Set mOrientationChanging of %s", w);
                w.setOrientationChanging(true);
                mWmService.mRoot.mOrientationChangeComplete = false;
                w.mLastFreezeDuration = 0;
            }
            w.mReportOrientationChanged = true;
        }, true /* traverseTopToBottom */);

        ...
    }
```
至此屏幕旋转的第二阶段的处理工作已经完成，下面我们来看第三阶段。

## 转屏动画的触发
我们已经将标志位mOrientationChanging和mReportOrientationChanged置为true，下面我们来看在大刷新过程中这两个标志位的作用：
在updateResizingWindowIfNeeded中会判断如果mReportOrientationChanged为true，则将当前窗口加入到Resizing列表mResizingWindows中，并且mOrientationChanging为true则将当前的窗口状态变更为DRAW_PENDING。
resize的相关log：`"Resize reasons for w=%s:  %s configChanged=%b " + "dragResizingChanged=%b reportOrientationChanged=%b" `
``` java
WindowState.java
void updateResizingWindowIfNeeded() {
        ...
        if (didFrameInsetsChange
                || configChanged
                || insetsChanged
                || dragResizingChanged
                || mReportOrientationChanged
                || shouldSendRedrawForSync()) {
            ProtoLog.v(WM_DEBUG_RESIZE,
                        "Resize reasons for w=%s:  %s configChanged=%b "
                                + "dragResizingChanged=%b reportOrientationChanged=%b",
                        this, mWindowFrames.getInsetsChangedInfo(),
                        configChanged, dragResizingChanged, mReportOrientationChanged);
                ...
            // 将当前的窗口状态变更为DRAW_PENDING
            if (getOrientationChanging() || dragResizingChanged) {
                if (dragResizingChanged) {
                    ProtoLog.v(WM_DEBUG_RESIZE,
                            "Resize start waiting for draw, "
                                    + "mDrawState=DRAW_PENDING in %s, surfaceController %s",
                            this, winAnimator.mSurfaceController);
                }
                winAnimator.mDrawState = DRAW_PENDING;
                if (mActivityRecord != null) {
                    mActivityRecord.clearAllDrawn();
                }
            }
            //当前窗口加入到Resizing列表mResizingWindows中
            if (!mWmService.mResizingWindows.contains(this)) {
                ProtoLog.v(WM_DEBUG_RESIZE, "Resizing window %s", this);
                mWmService.mResizingWindows.add(this);
            }
        }
        ...
    }
```
接下来在handleResizingWindows中,会遍历mResizingWindows中所有窗口，通过WindowState.reportResized去通知客户端进行窗口重绘。
``` java
RootWindowContainer.java
private void handleResizingWindows() {
        for (int i = mWmService.mResizingWindows.size() - 1; i >= 0; i--) {
            WindowState win = mWmService.mResizingWindows.get(i);
            if (win.mAppFreezing || win.getDisplayContent().mWaitingForConfig) {
                continue;
            }
            win.reportResized();
            mWmService.mResizingWindows.remove(i);
        }
    }
```
在reportResized中主要做两件事情：
1. 将标志位mReportOrientationChanged置为false。
2. fillClientWindowFramesAndConfiguration将最新的config更新到mClientWindowFrames和mLastReportedConfiguration以便传给客户端；此外还将标志位mLastConfigReportedToClient置为true，表示已经将最新的config发送给客户端。
3. 通知客户端进行窗口重新绘制。 
由于方向更新通知客户端重绘的log： `"Requested redraw for orientation change: %s", this `
``` java
    void reportResized() {

        //将标志位置为false
        final boolean reportOrientation = mReportOrientationChanged;
        mReportOrientationChanged = false;
        mDragResizingChangeReported = true;

        //将最新的config更新到mClientWindowFrames和mLastReportedConfiguration
        fillClientWindowFramesAndConfiguration(mClientWindowFrames, mLastReportedConfiguration,
                true /* useLatestConfig */, false /* relayoutVisible */);
        ...
        try {
            //通知客户端进行窗口重新绘制
            mClient.resized(mClientWindowFrames, reportDraw, mLastReportedConfiguration,
                    getCompatInsetsState(), forceRelayout, alwaysConsumeSystemBars, displayId,
                    mSyncSeqId, resizeMode);
            if (drawPending && reportOrientation && mOrientationChanging) {
                mOrientationChangeRedrawRequestTime = SystemClock.elapsedRealtime();
                ProtoLog.v(WM_DEBUG_ORIENTATION,
                        "Requested redraw for orientation change: %s", this);
            }
           ...
        } catch (RemoteException e) {
            setOrientationChanging(false);
            mLastFreezeDuration = (int)(SystemClock.elapsedRealtime()
                    - mWmService.mDisplayFreezeTime);
            Slog.w(TAG, "Failed to report 'resized' to " + this + " due to " + e);
        }
        Trace.traceEnd(TRACE_TAG_WINDOW_MANAGER);
    }
```
通知客户端之后，等待窗口绘制完成，同样是在updateResizingWindowIfNeeded中，由于mReportOrientationChanged已经被置为false，所以不会走原来加入mResizingWindows列表的分支。
若getOrientationChanging为true，且窗口已经isDrawn，则将标志位setOrientationChanging置为false。
相关log为：`"Orientation not waiting for draw in %s, surfaceController %s", this,winAnimator.mSurfaceController`

``` java
void updateResizingWindowIfNeeded() {

    else if (getOrientationChanging()) {
        if (isDrawn()) {
            ProtoLog.v(WM_DEBUG_ORIENTATION,
                    "Orientation not waiting for draw in %s, surfaceController %s", this,
                    winAnimator.mSurfaceController);
            setOrientationChanging(false);
            mLastFreezeDuration = (int)(SystemClock.elapsedRealtime()
                    - mWmService.mDisplayFreezeTime);
         }
    }
}
```

在大刷新中，如果所有的窗口都按照新的方向绘制完成，则会解除冻屏。即mOrientationChangeComplete为true时，则会调用stopFreezingDisplayLocked。
``` java
void performSurfacePlacementNoTrace() {
      ...
        if (mOrientationChangeComplete) {
            ...
            mWmService.stopFreezingDisplayLocked();
        }
        ...

        mWmService.scheduleAnimationLocked();

        if (DEBUG_WINDOW_TRACE) Slog.e(TAG, "performSurfacePlacementInner exit");
    }
```
那么mOrientationChangeComplete是什么时候被赋值的呢。
在WindowState.prepareSurfaces中如果正在进行角度变更，且当前窗口没有绘制完成，且rotation animation需要等待该窗口绘制完成，则将mOrientationChangeComplete置为false。
相关log：`"Orientation continue waiting for draw in %s", w`
``` java
WindowState.java
  void prepareSurfaces() {
        mIsDimming = false;
        applyDims();
        //继续查看WindowStateAnimator
        mWinAnimator.prepareSurfaceLocked(getSyncTransaction());
        super.prepareSurfaces();
    }

    void prepareSurfaceLocked(SurfaceControl.Transaction t) {
        final WindowState w = mWin;
        //当前窗口正在orientation 改变过程中
        if (w.getOrientationChanging()) {
            //当前窗口没有绘制完成
            if (!w.isDrawn()) {
                //旋转动画需要等待该窗口绘制完成
                if (w.mDisplayContent.shouldSyncRotationChange(w)) {
                    //将标志为mOrientationChangeComplete置为false
                    w.mWmService.mRoot.mOrientationChangeComplete = false;
                    mAnimator.mLastWindowFreezeSource = w;
                }
                ProtoLog.v(WM_DEBUG_ORIENTATION,
                        "Orientation continue waiting for draw in %s", w);
            } else {
                //当前窗口已经绘制完成，则将mOrientationChanging置为false。
                w.setOrientationChanging(false);
                ProtoLog.v(WM_DEBUG_ORIENTATION, "Orientation change complete in %s", w);
            }
        }
    }
```
mOrientationChangeComplete属性默认值为true，但是在每次scheduleAnimation的回调中，会将该值初始化为true。
``` java
    void scheduleAnimation() {
        if (!mAnimationFrameCallbackScheduled) {
            mAnimationFrameCallbackScheduled = true;
            //下一帧回调mAnimationFrameCallback
            mChoreographer.postFrameCallback(mAnimationFrameCallback);
        }
    }

private void animate(long frameTimeNs, long vsyncId) {
    //将标志位mOrientationChangeComplete置为true
    root.mOrientationChangeComplete = true;
     ...
     try {
        //调用prepareSurface，所有需要等待方向变更且没有绘制完的窗口都会将mOrientationChangeComplete置为false
        for (int i = 0; i < numDisplays; i++) {
            final int displayId = mDisplayContentsAnimators.keyAt(i);
            final DisplayContent dc = root.getDisplayContent(displayId);
            // Update animations of all applications, including those associated with
            // exiting/removed apps.
            dc.updateWindowsForAnimator();
            dc.prepareSurfaces();
        }
       
     } catch (RuntimeException e) {
            Slog.wtf(TAG, "Unhandled exception in Window Manager", e);
     }

    }
```
了解了mOrientationChangeComplete在何处被赋值，那么我们在了解一下该标志位在旋转动画中是如何控制解冻屏幕的。
安卓官方对这个变量的解释为：在方向改变期间，我们需要追踪该值来判断窗口是否已经按照新的方向绘制。在方向改变期间该值为false，直到窗口按照新的方向绘制完成。对于无缝旋转该值始终为true。
在结合prepareSurface以及scheduleAnimation，我们可以得出结论。在第i次大刷新时，如果方向改变，窗口则需要按照新的方向进行绘制，若窗口没有绘制完成，则需要将mOrientationChangeComplete置为false；在判断是否解冻屏幕时，由于该值为false，则继续冻结屏幕；大刷新最后会调用scheduleAnimation。当下一帧到来时，会将mOrientationChangeComplete置为true。在第i+1次大刷新时，如果此时窗口已经按照新的反向绘制完成，则不会更改mOrientationChangeComplete；在判断是否解冻屏幕时，由于该值为true，则执行解冻屏幕的操作。
下面我们继续分析，解冻屏幕都有哪些操作：
1. 首先判断当前是否在冻结屏幕。
2. 如果需要旋转的Display，满足以下条件则直接返回：waitingForRemoteRotation、mClientFreezingScreen、mOpeningApps不为0。
3. 如果以上条件均没有返回则，doStopFreezingDisplayLocked正式开启解冻屏幕。
``` java
    void stopFreezingDisplayLocked() {
        //1.
        if (!mDisplayFrozen) {
            return;
        }

        //2.
        final DisplayContent displayContent = mRoot.getDisplayContent(mFrozenDisplayId);
        final int numOpeningApps;
        final boolean waitingForConfig;
        final boolean waitingForRemoteRotation;
        if (displayContent != null) {
            numOpeningApps = displayContent.mOpeningApps.size();
            waitingForConfig = displayContent.mWaitingForConfig;
            waitingForRemoteRotation =
                    displayContent.getDisplayRotation().isWaitingForRemoteRotation();
        } else {
            waitingForConfig = waitingForRemoteRotation = false;
            numOpeningApps = 0;
        }

        if (waitingForConfig || waitingForRemoteRotation || mAppsFreezingScreen > 0
                || mWindowsFreezingScreen == WINDOWS_FREEZING_SCREENS_ACTIVE
                || mClientFreezingScreen || numOpeningApps > 0) {
            ProtoLog.d(WM_DEBUG_ORIENTATION, "stopFreezingDisplayLocked: Returning "
                    + "waitingForConfig=%b, waitingForRemoteRotation=%b, "
                    + "mAppsFreezingScreen=%d, mWindowsFreezingScreen=%d, "
                    + "mClientFreezingScreen=%b, mOpeningApps.size()=%d",
                    waitingForConfig, waitingForRemoteRotation,
                    mAppsFreezingScreen, mWindowsFreezingScreen,
                    mClientFreezingScreen, numOpeningApps);
            return;
        }

        //3.
        Trace.traceBegin(TRACE_TAG_WINDOW_MANAGER, "WMS.doStopFreezingDisplayLocked-"
                + mLastFinishedFreezeSource);
        doStopFreezingDisplayLocked(displayContent);
        Trace.traceEnd(TRACE_TAG_WINDOW_MANAGER);
    }
```
在doStopFreezingDisplayLocked
1. 将冻屏标志位mDisplayFrozen置为false。
2. 解冻Input dispatch。
3. 获取ScreenRotationAnimation，调用其dismiss开启旋转动画
解冻屏幕的log：`"stopFreezingDisplayLocked: Unfreezing now"`
``` java
WindowManagerService.java
private void doStopFreezingDisplayLocked(DisplayContent displayContent) {
        ProtoLog.d(WM_DEBUG_ORIENTATION,
                    "stopFreezingDisplayLocked: Unfreezing now");
        mFrozenDisplayId = INVALID_DISPLAY;
        //1.
        mDisplayFrozen = false;
        //2.
        mInputManagerCallback.thawInputDispatchingLw();
        mLastDisplayFreezeDuration = (int)(SystemClock.elapsedRealtime() - mDisplayFreezeTime);
        ...
        boolean updateRotation = false;

        //3.
        ScreenRotationAnimation screenRotationAnimation = displayContent == null ? null
                : displayContent.getRotationAnimation();
        if (screenRotationAnimation != null && screenRotationAnimation.hasScreenshot()) {
            ProtoLog.i(WM_DEBUG_ORIENTATION, "**** Dismissing screen rotation animation");
            DisplayInfo displayInfo = displayContent.getDisplayInfo();
            // Get rotation animation again, with new top window
            if (!displayContent.getDisplayRotation().validateRotationAnimation(
                    mExitAnimId, mEnterAnimId, false /* forceDefault */)) {
                mExitAnimId = mEnterAnimId = 0;
            }
            if (screenRotationAnimation.dismiss(mTransaction, MAX_ANIMATION_DURATION,
                    getTransitionAnimationScaleLocked(), displayInfo.logicalWidth,
                        displayInfo.logicalHeight, mExitAnimId, mEnterAnimId)) {
                mTransaction.apply();
            } else {
                screenRotationAnimation.kill();
                displayContent.setRotationAnimation(null);
                updateRotation = true;
            }
        } else {
            if (screenRotationAnimation != null) {
                screenRotationAnimation.kill();
                displayContent.setRotationAnimation(null);
            }
            updateRotation = true;
        }
        ...
    }
```
在dismiss中会调用startAnimation加载动画资源，并调用startScreenRotationAnimation开始动画
开始旋转动画的log：`"Start rotation animation. customAnim=%s, " + "mCurRotation=%s, mOriginalRotation=%s" `
``` java
    public boolean dismiss(SurfaceControl.Transaction t, long maxAnimationDuration,
            float animationScale, int finalWidth, int finalHeight, int exitAnim, int enterAnim) {
        if (mScreenshotLayer == null) {
            // Can't do animation.
            return false;
        }
        if (!mStarted) {
            ...
            startAnimation(t, maxAnimationDuration, animationScale, finalWidth, finalHeight,
                    exitAnim, enterAnim);

        }
        if (!mStarted) {
            return false;
        }
        mFinishAnimReady = true;
        return true;
    }

    private boolean startAnimation(SurfaceControl.Transaction t, long maxAnimationDuration,
            float animationScale, int finalWidth, int finalHeight, int exitAnim, int enterAnim) {
        if (mScreenshotLayer == null) {
            // Can't do animation.
            return false;
        }
        if (mStarted) {
            return true;
        }

        mStarted = true;

        // 根据动画id加载动画资源
        int delta = deltaRotation(mCurRotation, mOriginalRotation);
        final boolean customAnim;
        if (exitAnim != 0 && enterAnim != 0 ) {
            customAnim = true;
            mRotateExitAnimation = AnimationUtils.loadAnimation(mContext, exitAnim);
            mRotateEnterAnimation = AnimationUtils.loadAnimation(mContext, enterAnim);
            mRotateAlphaAnimation = AnimationUtils.loadAnimation(mContext,
                    R.anim.screen_rotate_alpha);
        } else {
            customAnim = false;
            switch (delta) { /* Counter-Clockwise Rotations */
                case Surface.ROTATION_0:
                    mRotateExitAnimation = AnimationUtils.loadAnimation(mContext,
                            R.anim.screen_rotate_0_exit);
                    mRotateEnterAnimation = AnimationUtils.loadAnimation(mContext,
                            R.anim.rotation_animation_enter);
                    break;
                case Surface.ROTATION_90:
                    mRotateExitAnimation = AnimationUtils.loadAnimation(mContext,
                            R.anim.screen_rotate_plus_90_exit);
                    mRotateEnterAnimation = AnimationUtils.loadAnimation(mContext,
                            R.anim.screen_rotate_plus_90_enter);
                    break;
                case Surface.ROTATION_180:
                    mRotateExitAnimation = AnimationUtils.loadAnimation(mContext,
                            R.anim.screen_rotate_180_exit);
                    mRotateEnterAnimation = AnimationUtils.loadAnimation(mContext,
                            R.anim.screen_rotate_180_enter);
                    break;
                case Surface.ROTATION_270:
                    mRotateExitAnimation = AnimationUtils.loadAnimation(mContext,
                            R.anim.screen_rotate_minus_90_exit);
                    mRotateEnterAnimation = AnimationUtils.loadAnimation(mContext,
                            R.anim.screen_rotate_minus_90_enter);
                    break;
            }
        }

        ProtoLog.d(WM_DEBUG_ORIENTATION, "Start rotation animation. customAnim=%s, "
                        + "mCurRotation=%s, mOriginalRotation=%s",
                customAnim, Surface.rotationToString(mCurRotation),
                Surface.rotationToString(mOriginalRotation));
        //初始化进入和退出动画
        mRotateExitAnimation.initialize(finalWidth, finalHeight, mOriginalWidth, mOriginalHeight);
        mRotateExitAnimation.restrictDuration(maxAnimationDuration);
        mRotateExitAnimation.scaleCurrentDuration(animationScale);

        mRotateEnterAnimation.initialize(finalWidth, finalHeight, mOriginalWidth, mOriginalHeight);

        mRotateEnterAnimation.restrictDuration(maxAnimationDuration);
        mRotateEnterAnimation.scaleCurrentDuration(animationScale);

        mAnimRunning = false;
        mFinishAnimReady = false;
        mFinishAnimStartTime = -1;

        if (customAnim) {
            mRotateAlphaAnimation.restrictDuration(maxAnimationDuration);
            mRotateAlphaAnimation.scaleCurrentDuration(animationScale);
        }

        if (customAnim && mEnteringBlackFrame == null) {
            try {
                Rect outer = new Rect(-finalWidth, -finalHeight,
                        finalWidth * 2, finalHeight * 2);
                Rect inner = new Rect(0, 0, finalWidth, finalHeight);
                mEnteringBlackFrame = new BlackFrame(mService.mTransactionFactory, t, outer, inner,
                        SCREEN_FREEZE_LAYER_BASE, mDisplayContent, false, mEnterBlackFrameLayer);
            } catch (OutOfResourcesException e) {
                Slog.w(TAG, "Unable to allocate black surface", e);
            }
        }

        if (customAnim) {
            mSurfaceRotationAnimationController.startCustomAnimation();
        } else {
            //针对非定制动画，则调用startScreenRotationAnimation
            mSurfaceRotationAnimationController.startScreenRotationAnimation();
        }

        return true;
    }
```
startScreenRotationAnimation分别开启display、screenshot动画以及color动画。
``` java

        void startScreenRotationAnimation() {
            try {
                mService.mSurfaceAnimationRunner.deferStartingAnimations();
                mDisplayAnimator = startDisplayRotation();
                mScreenshotRotationAnimator = startScreenshotRotationAnimation();
                startColorAnimation();
            } finally {
                mService.mSurfaceAnimationRunner.continueStartingAnimations();
            }
        }
```
下面我们看一下display动画具体是如何运行的:
创建LocalAnimationAdapter和WindowAnimationSpec，调用SurfaceAnimator的startAnimation，与过渡动画的运行机制一样。
``` java
        private SurfaceAnimator startDisplayRotation() {
            return startAnimation(initializeBuilder()
                            .setAnimationLeashParent(mDisplayContent.getSurfaceControl())
                            .setSurfaceControl(mDisplayContent.getWindowingLayer())
                            .setParentSurfaceControl(mDisplayContent.getSurfaceControl())
                            .setWidth(mDisplayContent.getSurfaceWidth())
                            .setHeight(mDisplayContent.getSurfaceHeight())
                            .build(),
                    createWindowAnimationSpec(mRotateEnterAnimation),
                    this::onAnimationEnd);
        }

        private SurfaceAnimator startAnimation(
                SurfaceAnimator.Animatable animatable,
                LocalAnimationAdapter.AnimationSpec animationSpec,
                OnAnimationFinishedCallback animationFinishedCallback) {
            SurfaceAnimator animator = new SurfaceAnimator(
                    animatable, animationFinishedCallback, mService);

            LocalAnimationAdapter localAnimationAdapter = new LocalAnimationAdapter(
                    animationSpec, mService.mSurfaceAnimationRunner);
            animator.startAnimation(mDisplayContent.getPendingTransaction(),
                    localAnimationAdapter, false, ANIMATION_TYPE_SCREEN_ROTATION);
            return animator;
        }
```
调用SurfaceAnimator.startAnimation便正式启动了转屏动画。