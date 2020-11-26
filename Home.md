# Documentation
This page gives more detailed documentation on react components and routes (pages).
## Routes
| Route        | Related Pages           | Details  |
| :------------- |:-------------| :-----|
| `Dashboard`  | `CommunityBoard`, `Challenges`, `Achievement`, `SavedResources` | The first page user sees after login in. |
| `CommunityBoard`      | `Cards`, `VideoDisplay` | A larger space for displaying all cards and videos. |
| `Login` |       |    Implemented [Firebase Authentication](https://firebase.google.com/docs/auth) for logging in with a Google account and FirebaseUI for the pre-built log in button. Users are redirected to dashboard on successful login. |
| `Resources` |     |    Resource articles are displayed from database. |

## Components



## Known Bugs
- `Dashboard`: there is a small lag between the landing page and dashboard when logging in, 
and any time user lands on dashboard.  


# ✨ Features wishlist
Some things we wanted to do, but didn't have time for in this project:
- `Dashboard`: user can delete a resource from their saved resources tab
- `CommunityBoard`: display videos and cards on in one page instead of splitting into two
- `Resources`: be able to sort resources by category (similar to sorting cards)
- `Resources`: implement some way to have user know which resources they already saved (e.g. change + button, permanently hide the + button)
- improve general UI so it looks more like [Michael's Figma](https://www.figma.com/file/leQGbh5aRYJfebGR9t2Thi/Respect-Me-Generation?node-id=2%3A2) (esp. comment modal, button states)