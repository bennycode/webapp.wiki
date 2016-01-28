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