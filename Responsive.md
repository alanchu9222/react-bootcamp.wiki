# FAQ - Responsive websites
### Problem: Screen text look too small on mobile device 
* Ensure that "head" section contains the following: set width to device screen width
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
### Problem: BAckground image does not occupy full screen even when css indicates background-size:cover
* Ensure the height property of "body" section is 100vh
### Bootstrap Navbar Collapsing Menu Does not stay open when User selects the menu
*   .navbar-collapse.collapse:not(.show) {
*    display: none !important;
*  }

```
@media (max-width: 400px) {
  .navbar-header {
    float: none;
  }
  .navbar-toggle {
    display: block;
  }
  .navbar-collapse {
    border-top: 1px solid transparent;
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1);
  }
  .navbar-collapse.collapse:not(.show) {
    display: none !important;
  }
  .navbar-nav {
    float: none !important;
    margin: 7.5px -15px;
  }
  .navbar-nav > li {
    float: none;
  }
  .navbar-nav > li > a {
    padding-top: 10px;
    padding-bottom: 10px;
  }
}
```
