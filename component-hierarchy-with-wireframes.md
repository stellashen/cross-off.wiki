# React Component Hierarchy with Wireframes

The component hierarchy below includes all the views and the components of each view. Any component ending in `Container` will `connect` its nested component to the Redux store.

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar
+ `NavBar`
  + Components:
    + `NavBarContainer` + `NavBar`
      + State: `session`

Before sign in (splash page):

![dashboard](https://github.com/stellashen/cross-off/blob/master/wiki/wireframes/1.splash.png)

**Note:** All other components are rendered inside of `MainPage` after sign in.

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/signup` and `/#/signsin`
  + State: `errors.session`

![dashboard](https://github.com/stellashen/cross-off/blob/master/wiki/wireframes/2.signup.png)
![dashboard](https://github.com/stellashen/cross-off/blob/master/wiki/wireframes/3.signin.png)

## Dashboard

![dashboard](https://github.com/stellashen/cross-off/blob/master/wiki/wireframes/updated_v2/4.png)

### Sidebar
+ `Sidebar`
  + Components:
    + `UserProfileContainer` + `UserProfile`
    + `ListContainer` + `List`

### List Show
The current list is the list selected from the sidebar.
When a list is selected, show that list and the tasks in that list.
When "All" is selected, show all lists.

+ `ListIndexContainer` + `ListIndex`
  + Components:
    + `ListIndexItemContainer` + `ListIndexItem`
      + `TaskIndexItemContainer` + `TaskIndexItem`

### Task Show
+ `TaskDetailContainer` + `Task Detail`

![dashboard](https://github.com/stellashen/cross-off/blob/master/wiki/wireframes/updated_v2/5.png)

### List Form
+ `ListFormContainer` + `ListForm`

![dashboard](https://github.com/stellashen/cross-off/blob/master/wiki/wireframes/updated_v2/6.png)

### Tasks Search
+ `SearchBar`
  + Components:
    + `TaskIndexItemContainer` + `TaskIndexItem`
![dashboard](https://github.com/stellashen/cross-off/blob/master/wiki/wireframes/updated_v2/7.png)

### Note
The following functionalities are not included in MVPs and will not be implemented before finishing all MVPs.
- Today/Next 7 days/Inbox.
- PriorityButton.
- Checklist inside task detail.
