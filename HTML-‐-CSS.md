By supersimpledev

Reference - https://supersimple.dev/html

# Basics
Exercises and solutions https://github.com/SuperSimpleDev/html-css-course-2022/tree/main/1-exercise-solutions

## Buttons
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

0.15s is ideal transition time
```html
transition: opacity 0.15s;
transition: background-color 1s, color 1s;
```

Shadows - `box-shadow: horizontal-position(px) vertical-position(px) blur(px) color`

rgba(0,0,0,0.15) - rgb with opacity(4th value)
```html
box-shadow: 5px 5px 10px rgba(0,0,0,0.15);
```

### CSS Box model
1. Margin
2. Border
3. Padding

* By default all elements are aligned based on text, since browsers in beginning were text-based
![image](https://github.com/prmanu72/web-top/assets/94923421/aa84112b-1e46-4acf-ba73-fbcc383944a6)


## Text
1. HTML Entity codes for special characters. For example, &#183; code for middle dot
2. CSS Specificity - class name selector > element name selector
```html
/* class name selector*/
.video-editor{ 
  font-size: 20px;
}
/* element name selector*/
p{    
 font-size: 15px;
}
```
