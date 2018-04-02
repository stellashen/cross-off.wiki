# React Component Hierarchy with Wireframes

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

## Sidebar
+ `Sidebar`
  + Components:
    + `UserProfileContainer` + `UserProfile`
      + State: `user`
