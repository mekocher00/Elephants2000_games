# Elephants2000_games

## Moss & Ember shared leaderboard and recipes

The game stores its leaderboard and player-created recipes in the Firebase
Realtime Database configured in `index.html`. Both are readable by everyone;
Firebase anonymous authentication allows each browser to write only to its own
user-ID branch. The player name and score are client-submitted, so this is not a
cheat-proof competition. The board combines entries with the same name
(case-insensitive), showing the one with the highest item count so a changed
anonymous browser ID does not create multiple visible rows. Old duplicate
records remain in Firebase because clients cannot delete another anonymous
user's data. Anonymous identities are specific to a browser and can change if
its site data is cleared.

The remembered player name and discovered-item inventory are saved locally.
When Firebase still recognizes the browser's anonymous identity, the game can
restore the matching player name automatically. Firebase stores leaderboard
scores and shared recipes, not each player's discovered-item inventory; clearing
browser site data can therefore require signing in again and cannot recover the
local inventory.

To enable the shared board in the Firebase project:

1. In **Authentication → Sign-in method**, enable **Anonymous**.
2. Create or enable the Realtime Database at the URL configured in `index.html`.
3. In **Realtime Database → Rules**, publish these rules:

```json
{
  "rules": {
    "leaderboard": {
      ".read": true,
      "$uid": {
        ".write": "auth != null && auth.uid === $uid",
        ".validate": "newData.hasChildren(['name', 'items', 'updated'])",
        "name": {
          ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 24"
        },
        "items": {
          ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() <= 5000"
        },
        "updated": {
          ".validate": "newData.isNumber()"
        },
        "$other": {
          ".validate": false
        }
      }
    },
    "sharedRecipes": {
      ".read": true,
      "$uid": {
        ".write": "auth != null && auth.uid === $uid",
        "$recipeId": {
          ".validate": "$recipeId.matches(/^[0-9]+_[a-z0-9_]+_[0-9]+_[a-z0-9_]+$/) && newData.hasChildren(['a', 'b', 'result', 'player', 'created']) && newData.child('a').isString() && newData.child('a').val().matches(/^[a-z0-9_]+$/) && newData.child('b').isString() && newData.child('b').val().matches(/^[a-z0-9_]+$/) && newData.child('result').isString() && newData.child('result').val().matches(/^[a-z0-9_]+$/)",
          "a": {
            ".validate": "newData.isString() && newData.val().matches(/^[a-z0-9_]+$/)"
          },
          "b": {
            ".validate": "newData.isString() && newData.val().matches(/^[a-z0-9_]+$/)"
          },
          "result": {
            ".validate": "newData.isString() && newData.val().matches(/^[a-z0-9_]+$/)"
          },
          "things": {
            ".validate": "newData.numChildren() <= 3",
            "$thingId": {
              ".validate": "$thingId.matches(/^(c|catalog)_[a-z0-9_]+$/) && newData.hasChildren(['drawing', 'name', 'color'])",
              "drawing": {
                ".validate": "newData.isString() && newData.val().matches(/^[a-z0-9]+$/)"
              },
              "name": {
                ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 24 && newData.val().matches(/^[^<>]+$/)"
              },
              "color": {
                ".validate": "newData.isString() && newData.val().matches(/^(earth|water|fire|nature|sky|life|made|magic)$/)"
              },
              "$other": {
                ".validate": false
              }
            }
          },
          "player": {
            ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 24 && newData.val().matches(/^[^<>]+$/)"
          },
          "created": {
            ".validate": "newData.isNumber()"
          },
          "$other": {
            ".validate": false
          }
        }
      }
    }
  }
}
```

The public leaderboard can be opened from the welcome screen without signing
into a player profile. Firebase configuration values in a browser game are
public by design; access control is enforced by the database rules above.
Saved player-created recipes are published automatically. Other players receive
them in real time, can combine the ingredients, and see the shared result and
recipe in their encyclopedia once discovered. The built-in encyclopedia also
includes hundreds of curated painting, carving, sculpture, and field-guide
recipes; these are based on recognizable subjects and existing game materials.
