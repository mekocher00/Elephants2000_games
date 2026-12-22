# Elephants2000_games

## Moss & Ember shared leaderboard

The game stores its leaderboard in the Firebase Realtime Database configured in
`index.html`. Scores are readable by everyone; Firebase anonymous authentication
allows each browser to submit only its own entry. The player name and score are
client-submitted, so this is not a cheat-proof competition. Anonymous identities
are specific to a browser and can change if its site data is cleared.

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
    }
  }
}
```

The public leaderboard can be opened from the welcome screen without signing
into a player profile. Firebase configuration values in a browser game are
public by design; access control is enforced by the database rules above.
