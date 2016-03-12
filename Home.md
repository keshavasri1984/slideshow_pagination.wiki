# Hybrid ui component for slideshow and pagination

Works in two modes 
* slideshow
* Pagination

The mode pagination takes a bunch of html elements(prefferred div) and keeps them into the number of pages as per the given options for row and column counts.

The page has default navigation along with the slide navigation. The default animation hides the previous page and fades in the next page requested as shown in https://youtu.be/R9gN5ISvMro

We can write custom code on what to do when an Item is selected from page. For example if I want to highlight the selected item from the existing items of the page, the component allows us to do that. See the example below.

https://youtu.be/CeRIngoroSo

Also as explained earlier, the default animation for transition can be enabled by setting a simple property which will be explained later in the coming sections.

The same component can be used as the slideshow component by simply making the row and column count as 1. Also the page transition applies the same here (user preference counted between default vs slide)

http://postimg.org/image/6sqr9wi9v/

Currently, The pages and the slides does not have full control through the functions of the component. However these functions will be added in the future releases.

Custom radio buttons are used as tracking controls in the slides and these are not coming as part of out of box solution and can be used if required.

Please refer the following screenshots below on the same.

http://postimg.org/image/rnorv4d61/
Fig: Custom Radio buttons embedded as tracker controls