## Endpoints

- http://www.welovecoding.com/rest/service/v1/categories (Categories)
- http://www.welovecoding.com/rest/service/v1/category/8 (Playlists of category "8")
- http://www.welovecoding.com/rest/service/v1/playlist/16 (Videos of playlist "16")

## Examples

### Categories

```json
[ 
  { 
    "id": 8, 
    "name": "Android", 
    "color": "#8CBE29", 
    "numberOfVideos": 211, 
    "availableLanguages": [ 
      "German", 
      "English" 
    ] 
  },  
  … 
]
```

### Playlists

```json
[
  { 
    "id": 16, 
    "name": "Android in 90 Minuten", 
    "language": "German", 
    "categoryName": "Android", 
    "providerName": "YouTube", 
    "numberOfVideos": 1, 
    "description": null, 
    "owner": { 
      "name": "Lars Vogel", 
      "website": "http://www.vogella.com/", 
      "description": null 
    }, 
    "status": { 
      "playable": true, 
      "errorless": true, 
      "embeddable": true 
    },     "difficulty": null 
  }, 
  ... 
]
```

### Videos

```json
[ 
  { 
    "id": 304, 
    "name": "GameDuell Mobile Tech Talk", 
    "description": null, 
    "code": "jvM1THD1xSo", 
    "previewImageUrl": "http://img.youtube.com/vi/jvM1THD1xSo/1.jpg", 
    "downloadUrl": null, 
    "permalink": "http://www.welovecoding.com/tutorials/android/android-in-90-
minuten?video=0" 
  },
  ...
]
```