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
![dashboard]()

**Note:** All other components are rendered inside of `MainPage` after sign in.

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/signin` and `/#/signup`
  + State: `session`

![dashboard]()
