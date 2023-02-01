## Organization for Frontend Components:

+ `<Root />`
+ `<App />`

## If not logged in:
+ `/`
    + `SplashPage`
        + `<Navbar />`
        + `<SearchBar>` - sing-in is not require to search
        + `<SignUpPrompt />`
        + `<Footer /> `
    > TBD - On Zillow it's seems like when you try to sign up, it doesn't take you to the sign up page. It just pops up a modal.
    + `<LoginForm />`
    + `<SignUpForm />`


## If logged in:
+ `/` (exact)
+ `/homes`
    + `<NavBar />`
    + `<SearchBar />`
    + `<GoogleMap />` (map of listings based on location)
    + `<HomesIndex />` (listings in a grid based on location)
    + `<Footer />`
+ `/homedetails/:id` - home details popup
    + `<HomePhotos />`
    + `<HomeInfo />`
+ `/myvillow/yourhome`
    + `<NavBar />`
    + `<HomeInfo />`

