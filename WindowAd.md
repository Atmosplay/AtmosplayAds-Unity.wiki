## Create a WindowAd
The first step toward displaying a window ads is to create a WindowAd object in a C# script attached to a GameObject.  

```c#
using System;
using UnityEngine;
using AtmosplayAds.Api;
using AtmosplayAds.Common;
public class AtmosplayWindowAdSceneScript : MonoBehaviour
{
#if UNITY_ANDROID
  const string AtmosplayAds_App_ID_WindowAd = "Your_AtmosplayAds_App_ID_WindowAd_Android";
  const string AtmosplayAds_AdUnit_ID_WindowAd = "Your_AtmosplayAds_AdUnit_ID_WindowAd_Android";
#elif UNITY_IOS
  const string AtmosplayAds_App_ID_WindowAd = "Your_AtmosplayAds_App_ID_WindowAd_iOS";
  const string AtmosplayAds_AdUnit_ID_WindowAd = "Your_AtmosplayAds_AdUnit_ID_WindowAd_iOS";
#else
  const string AtmosplayAds_App_ID_WindowAd = "unexpected_platform";
  const string AtmosplayAds_AdUnit_ID_WindowAd = "unexpected_platform";
#endif

  WindowAd windowAd;

  void Start() 
  {
    AdOptions adOptions = new AdOptionsBuilder()
      .SetChannelId("")
      .build();

    //After creating the WindowAd object, the SDK will start requesting ads
     windowAd = new WindowAd(AtmosplayAds_App_ID_WindowAd, AtmosplayAds_AdUnit_ID_WindowAd, gameObject, adOptions);
        windowAd.OnAdLoaded += HandleWindowAdLoaded;
        windowAd.OnAdFailedToLoad += HandleWindowAdFailedToLoad;
        windowAd.OnAdStarted += HandleWindowAdStart;
        windowAd.OnAdClicked += HandleWindowAdClicked;
        windowAd.OnAdFinished += HandleWindowAdFinished;
        windowAd.OnAdClosed += HandleWindowAdClosed;
        windowAd.OnAdFailToShow += HandleWindowAdFailToShow;
  }

#region WindowAd callback handlers
public void HandleWindowAdLoaded(object sender, EventArgs args)
{
    print("atmosplay---HandleWindowAdLoaded");
}

public void HandleWindowAdFailedToLoad(object sender, AdFailedEventArgs args)
{
    print("atmosplay---HandleWindowAdFailedToLoad:" + args.Message);
}

public void HandleWindowAdStart(object sender, EventArgs args)
{
    print("atmosplay---HandleWindowAdStart");
}

public void HandleWindowAdClicked(object sender, EventArgs args)
{
    print("atmosplay---HandleWindowAdClicked");
}


public void HandleWindowAdFinished(object sender, EventArgs args)
{
    print("atmosplay---HandleWindowAdFinished");
}


public void HandleWindowAdClosed(object sender, EventArgs args)
{
    print("atmosplay---HandleWindowAdClosed");
}

// warning:
// if you receive this delegate, call `Destroy()` first.
// then rebuild the window ad object by `new WindowAd()`
// and when you receive the `HandleWindowAdLoaded()` delegate, show ad at appropriate time.
public void HandleWindowAdFailToShow(object sender, EventArgs args)
{
    print("atmosplay---HandleWindowAdFailToShow");
}
#endregion
}
```  

### Determine If WindowAd Has Been Loaded

```c#
if (windowAd != null)
{
windowAd.IsReady()
}
```

### Set the position and width of the WindowAd display

First please create a windowAdview GameObjet at the position where you need to display the window ads in the game：
<img src='resources/windowAdview.png'>  

```c#
if (windowAd != null)
{
  windowAd.SetPointAndWidth(windowAdview.transform);
}
```

### Set angle for windowAd
warnings:
1. only iOS support
2. please call this method before show windowAd
```c#
if (windowAd != null)
{
  windowAd.SetAngle(angle);
}
```

### Show WindowAd
Call this method to place the window ad on the screen.

Warning:
1. This method is called for the first time after initialization.
2. If you want to update the position, call the `UpdatePointAndWidth()` please.
3. If you want to show again after hiding, call the `ShowAgainAfterHiding()` please.

```c#
if (windowAd != null)
{
if(windowAd.IsReady())
{
  windowAd.Show();
}
}
```

### Update WindowAd position and Size

```c#
  //If you want to update the position and size of the window ads, please update the position and size of the windowAdview GameObject in the game first, then use the following interface to update the window ads to the new position
if (windowAd != null)
{
  windowAd.UpdatePointAndWidth(windowAdview.transform);
}
```

## Hide WindowAd
Make the windowAd's hidden value to Yes.
Then the user can't see the ad in screen.

```c#
if (windowAd != null)
{
    windowAd.Hide();
}
```

### ShowAgainAfterHiding WindowAd
Make the windowAd's hidden value to No.
Then the user will see the ad again.

```c#
if (windowAd != null)
{
    windowAd.ShowAgainAfterHiding();
}
```

## Destroy WindowAd

```c#
if (windowAd != null)
{
    windowAd.Destroy();
    windowAd = null;
}
```