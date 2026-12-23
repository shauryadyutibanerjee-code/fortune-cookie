# Fortune Fright

A fortune cookie site: crack a cookie for a random fortune, keep a history of what you got, add friends to see each other's fortunes, and open cookies together in group sessions. Visitors can suggest fortunes, and the owner approves them from a Review tab.

It is one static page (`index.html`), live at https://fortune-fright.onrender.com, with Firebase for the database and sign-in. Until the Firebase config is filled in, it runs as an offline preview: cookies work and history is kept in the browser, but friends, groups and sharing are off.

## Setup (one time)

1. **Firebase web config.** Firebase console → Project settings → General → Your apps → register a web app (`</>`) if there is none. Copy `apiKey` and `appId` into `CONFIG` near the top of the script in `index.html`.
2. **Sign-in providers.** Authentication → Sign-in method → enable **Anonymous** (lets visitors use the site as guests) and **Google** (keeps fortunes and friends across devices, and is how the owner signs in).
3. **Authorized domain.** Authentication → Settings → Authorized domains → add `fortune-fright.onrender.com`.
4. **Rules.** Firestore → Rules → paste `firestore.rules` and publish.
5. **Make yourself the owner.** Open the site, use the account button (top right) to sign in with Google, and copy the user ID it shows. Put it in place of `PASTE_YOUR_UID_HERE` in the rules and publish again. Reload the site and the Review tab appears.
6. **Fill the jars.** In Review, pick a jar and press *Add starter set*, or add your own. An empty jar falls back to the starter set built into the page.

## Features

- **Cookie:** textured, traditionally shaped cookie on a plate that cracks along a jagged seam, with crumbs and sound. The paper slides out with lucky numbers, and its back teaches a phrase in another language. About 1 in 15 cookies is golden. Fortunes written by visitors print on red paper marked *Created by a user*.
- **My fortunes:** every cookie opened, with day streak, golden and favorite counts, filters, search, copy and delete with undo.
- **Friends:** each person gets a 6-character friend code and an invite link. Adding someone lets *them* see *your* fortunes. Once they add you back, you see theirs. Includes an "Added you" inbox and a feed of friends' latest fortunes.
- **Group:** the host starts a session with a 5-character code (up to 12 people). The host presses *Crack together*, everyone gets a 3-2-1 countdown, every cookie cracks at once, and all the fortunes are dealt out as cards. Multiple rounds are supported.
- **Share a fortune / Review:** visitors suggest fortunes. The owner edits them, approves them as normal or golden, or rejects them, and manages four jars: front normal, front golden, back normal, back golden.

## Data (Firestore)

| Path | What | Who can read / write |
|---|---|---|
| `fortunes/{id}`, `fortunesGold/{id}` | fortune fronts (normal, golden) | everyone / owner |
| `phrases/{id}`, `phrasesGold/{id}` | language phrases for the backs (normal, golden) | everyone / owner |
| `submissions/{id}` | suggested fortunes | owner / any signed-in visitor can create |
| `users/{uid}` | name, friend code | signed-in / that user |
| `users/{uid}/history/{id}` | opened fortunes | that user and people they added / that user |
| `users/{uid}/friends/{fid}` | who they added | that user and `fid` / that user |
| `users/{uid}/inbox/{from}` | "added you" notices | that user / the adder |
| `codes/{code}` | friend code → user | look-up only / the code's user |
| `sessions/{code}` and `/members/{uid}` | group sessions | signed-in / host, and each member for their own entry |

## Notes

- The Firebase config values are public by design. The rules are what protect the data.
- Anyone can send suggestions, so a bot could flood the review queue. If that happens, add Firebase App Check.
- Free-plan limits (Spark): 50,000 reads and 20,000 writes per day.
