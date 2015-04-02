# Fuel UX Marketing Cloud Theme Redlines Questions: Spring 2015

## Overview
Recently there were [several "redlines" issues created in the fuelux-mctheme project][1].

The issues are in need of fleshing out with details.

This page is an attempt to aggregate those questions in one place.

## Questions grouped by issue

### Repeater Styling ([view issue][2])

#### We need the hex values for several colours

- [ ] Column header gradient colours: what ought they be _exactly_ (for start and finish)
- [ ] List row hover colour
- [ ] List row selected colour
- [ ] List row selected and hovered colour
- [ ] List column sorted colour
- [ ] List column sorted within a selected row colour
- [ ] List column sorted within a selected _and hovered_ row colour

#### Questions about header and footer button sizes

The specification says 6 pixels padding is to be used, but the artwork shows that it is actually drawn as 8 pixels.

Which is correct?

An even bigger question is about which elements get the padding?

Do we make the padding above and below buttons 6px, as specified? If so, is this only for the "buttons" and not for drop downs and such (which will almost certainly be taller) ?

If we make sure the padding for buttons is only 6px, the filter drop down will look strangely close to the top and bottom of the footer or header.

If we make sure the tallest item in the group has the 6px, the buttons will almost always end up with way more than 6px.

There are screenshots avaialable at the [actual issue page][3].



## Colophon

@(Salesforce)[mctheme|fuelux|markdown|issues|redlines]



[Back to top](#fuel-ux-marketing-cloud-theme-redlines-questions-spring-2015)


  [1]: https://github.com/ExactTarget/fuelux-mctheme/labels/Confirmed%20Bug "issues in the fuelux-mctheme project"
  [2]: https://github.com/ExactTarget/fuelux-mctheme/issues/215
  [3]: https://github.com/ExactTarget/fuelux-mctheme/issues/215#issuecomment-88156732

