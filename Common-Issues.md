# There's a gap at the bottom of the page

## The gap appears on load
Try disabling the `forceHeight` option (set it to `false`).

## The gap appears on mobile after inputs loose focus
Mobile browsers seem to scroll the page when the input would be covered by the keyboard, and don't scroll back `onfocusout`. For those using jQuery, the easiest way to fix this is probably: 

```$('input').focusout(function() {
        if (mobile) {
            window.scrollTo(0, 0);
        }
});```