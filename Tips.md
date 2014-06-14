Here's the place for some useful tips when using skrollr.

## Debugging mobile

**Note:** the below is only true for Chrome < 32. Starting with Chrome 32 someone needs to put a new tutorial here. So far see http://thenextweb.com/google/2013/12/03/google-launches-beta-chrome-devtools-mobile-lets-developers-debug-web-apps-via-emulation-screencasting/#!svtBs . Most of the below still applies, but the UI changed.

Debugging a (skrollr) website on mobile is a pain. Especially when you're new to skrollr and don't know what the `#skrollr-body` is about. Here's a handy tip: unless you're debugging device/os specific bugs, you can easily debug mobile with Chrome on desktop. Just switch your user-agent to mobile (e.g. iOS) and enable `Emulate touch events` and skrollr will switch to mobile mode. Refresh the page after changing the settings in order for them to take effect. Here's a screenshot of the Chrome developer tools (open this settings overlay with the little gear in the bottom right corner):

![screenshot from 2013-10-15 19 11 21](https://f.cloud.github.com/assets/679144/1335779/0e1e3520-35be-11e3-8b02-18d615d24ab7.png)

## Only animate when scrolling down

```js
skrollr.init({
    beforerender: function(data) {
        return data.curTop > data.lastTop;
    }
});
```

## Output the current scroll position

Put a little scroll position indicator top right.

```css
.scrollpos{
	position: fixed;
	z-index: 100;
	background: #ffffff;
	top: 0;
	right: 0;
}
```

```html
<div class="scrollpos"></div>
```

```js
skrollr.init({
    render: function(data) {
        document.querySelector('.scrollpos').innerHTML = data.curTop;
    }
});
```

## Update browser's URL hash id/anchor on scrolling

Recipe by [lolmaus (Andrey Mikhaylov)](http://github.com/lolmaus/).

So your page consists of sections, each section has a unique id or anchor and you would like browser's URL update with current section's id/anchor as you scroll.

This is possible with Skrollr! But you'll need to help him.

First, create a menu with links to page sections:

```html
<nav><ul>
  <li><a href='#home'>Home</a></li>
  <li><a href='#about'>About</a></li>
  <li><a href='#goods'>Goods</a></li>
  <li><a href='#services'>Services</a></li>
</ul></nav>
```

Tie each `<li>` to corresponding page section with Skrollr's `data-anchor-target` (read [this](https://github.com/Prinzhorn/skrollr#relative-mode-or-viewport-mode) for info). Then add some Skrollr transitions:

```html
<li
  data-anchor-target="#about"
  data--200-center-bottom="opacity: 0.2;"
  data--200-center-top="opacity: 1;"
  data-200-center-bottom="opacity: 1;"
  data-200-center-top="opacity: 0.2;"
>
```

From now on, Skrollr will apply the `skrollable-between` classname to those `<li>` elements, whose corresponding page sections are currently visible on the page. And we're gonna exploit that feature! :D

When initializing Skrollr, you can assign a callback to the `render` parameter. This callback will fire during scrolling. In that callback, you need to:

1. Retrieve the list of currently active menu items (those who have the `skrollable-between` classname).
2. Decide which of the active menu items to consider current. If there's only one active item, the choice is obvious. If there's more than one, i suggest you pick the second one.
3. Retrieve the value of the `href` attribute of the link of the current menu item.
4. Update browser URL with that value.

Note that Skrollr hijacks vanilla browser behavior of scrolling the page to the current item on page load. So we have to work around that. Even worse, Skrollr executes the `render` callback multiple times on page load, resetting the browser's URL hash to that of the first page section. To work around this issue:

1. Before initializing Skrollr, read the hash from browser's URL.
2. Set a timer for 500-1000 ms that would reset the hash scroll the page to the beginning of the corresponding section. The simpliest way to do this is to use [the `click` method](https://github.com/Prinzhorn/skrollr-menu#programmatically-triggering-a-click) of the [skrollr-menu](https://github.com/Prinzhorn/skrollr-menu) plugin.

The timer approach is kinda ugly. If you have a better idea, please leave a comment [here](https://github.com/Prinzhorn/skrollr/issues/269).

Another issue you'll have to work around is the fact that Skrollr executes `render` callback hundreds of times per second during scrolling. You definitely don't want your callback to run that much: that's completely unnecessary and will slow down the browser.

So you need to throttle your callback. If you happen to use a standard library extension plugin like [Lo-Dash](http://lodash.com/docs#throttle) in your project, use it's [throttle](http://lodash.com/docs#throttle) method. If you don't, you can use the tiny [jquery.timer-tools](https://github.com/lolmaus/jquery.timer-tools#throttle--mstimeout-context-callback-) plugin.

Here's a demo that embraces all of the above, written in comfy CoffeeScript:

* Demo: http://jsbin.com/gozota/7
* Source: http://jsbin.com/gozota/7/edit?html,css,js