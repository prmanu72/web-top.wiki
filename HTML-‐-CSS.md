By supersimpledev

Reference - https://supersimple.dev/html

# Basics
hover

active

opacity: 0.65; /* value 0(transparent) to 1(opaque)*/

```html
<style type="text/css">
.subscribe{
	background-color: red;
	color: white; 
	border: none;
	height: 35px;
	width: 97px;
	border-radius: 4px;
	font-weight: 530;
	cursor: pointer;
}
/*hover and active are psuedo class. These styles are added in addition to above styles*/
/*style applied when hovered*/
.subscribe:hover{
	opacity: 0.65; /* value 0(transparent) to 1(opaque)*/
}
/*style applied when clicked. Active style is applied on top of above two. Since it can only be active when it is hovered*/
.subscribe:active{
	opacity: 0.5; 
}
```
transition 
`transition: property time;`
```html
transition: opacity 0.15s;
transition: background-color 1s, color 1s;
```