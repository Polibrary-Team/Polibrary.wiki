# Expand
Expand is done with `/`. It allows you to add matching data to multiple JSON objects at once.

Let's look at an example:

Writing this:
```json
    "unitData": {
        "giant": {
            "health": 100
        },
        "mindbender": {
            "health": 100
        }
    }
```
... is the same as this:
```json
    "unitData": {
        "giant/mindbender": {
            "health": 100
        }
    }
```
... and this applies to everything, and you can even put as many as you want:
```json
    "unitData": {
        "giant/mindbender/warrior/mooni": {
            "health": 100,
            "movement": 2,
            "defence": 20
        }
    }
```