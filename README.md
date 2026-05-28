# moon-bar

Moon-phase config for waybar made in C.

## setup

add this to *style.css* in waybar root:
```css
#custom-moon {
	font-weight: bold;
	color: #80c0e0
}
```

add this to *config* in waybar root:
```json
"custom/moon": {
	"exec": "~/.config/waybar/moon/moon-bar",
	"interval": 900
},

```

