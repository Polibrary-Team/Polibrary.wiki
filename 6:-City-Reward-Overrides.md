# cityRewardOverrides
Specifies which city rewards should override others. First reward is the one you want to override. Second is the one that would override the first.
Note: If you are overriding with a city reward, the one you override with should usually have "hidden" set to true. More information is available in the  [[5: City Rewards]] section.
```json
"xinxi": {
	"cityRewardOverrides": {
		"superunit": "myverycoolcityreward"
	}
},
```
