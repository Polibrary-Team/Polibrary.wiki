# Linking Polibrary to your mod
Before you can use the vast amount of premade abilities, or the gld tools, you must list Polibrary as a dependency in your manifest.json file. (More info in polymod wiki)

Example of a manifest.json that has Polibrary 2.1.4.8 set as a dependency:
```json
{
    "id": "yourverycoolmod",
    "name": "my very cool mod that I've made",
    "version": "1.0",
    "authors": [
        "author1", "author2"
    ],
    "dependencies": [
        {
            "id": "polibrary",
            "min": "2.1.4.8"
        }
    ]
}
```