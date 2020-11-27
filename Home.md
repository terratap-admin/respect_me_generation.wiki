# Documentation
This page gives more detailed documentation on react components and routes (pages).
## Routes
| Route   (.js)  | Related Pages           | Details  |
| :------------- |:-------------| :-----|
| `Dashboard`  | `CommunityBoard`, `Challenges`, `Achievement`, `SavedResources` | The first page user sees after login in. |
| `CommunityBoard`      | `Cards`, `VideoDisplay` | A larger space for displaying all cards and videos. Note: is also being used as a component by on the `Dashboard` route.|
| `Login` |       |    Implemented [Firebase Authentication](https://firebase.google.com/docs/auth) for logging in with a Google account and FirebaseUI for the pre-built log in button. Users are redirected to dashboard on successful login. |
| `Resources` |     |    Resource articles are displayed from database. |

## Components
### Dashboard-related
| Component (.js)   | Related Components | Details  |
| :------------- |:-------------| :-----|
| `Achievement`| `Dashboard`, `Badge`| Displays the badges users achieved by completing challenged|
| `SavedResources` | `Dashboard`, `ResourceEntryCard`| Displays the resources that users saved in the Resources route |
| `CommunityBoard` | `Dashboard`, `Cards`, `VideoDisplay` | Displays the cards and videos from all users, sorting cards by time and tags|
| `ChallengeEntry` | `Dashboard`| Displays the completed challenge information|
| `ChallengeGameModal` | `Dashboard`, `ChallengeModalStep1`, `ChallengeModalStep2`| The modal that appears when clicking “Start Challenge button”. The user must select a tag and can either skip or accept the randomly generated challenge.
| `ChallengeCurrent` | `Dashboard`| Displays the active challenge information.|

## Known Bugs
- `Dashboard`: there is a small lag between the landing page and dashboard when logging in, 
and any time user lands on dashboard while contents are loading.  


# ✨ Features wishlist
Some things we wanted to do, but didn't have time for in this project:
- `Dashboard`: user can delete a resource from their saved resources tab
- `CommunityBoard`: display videos and cards on in one page instead of splitting into two
- `Resources`: be able to sort resources by category (similar to sorting cards)
- `Resources`: implement some way to have user know which resources they already saved (e.g. change + button, permanently hide the + button)
- improve general UI so it looks more like [Michael's Figma](https://www.figma.com/file/leQGbh5aRYJfebGR9t2Thi/Respect-Me-Generation?node-id=2%3A2) (esp. comment modal, button states)