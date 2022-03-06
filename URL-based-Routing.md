Vue-router 4 handles the heavy-lifting here
### Basic Route, and Sub-Route Definitions
```js
{
    path: '',
    name: 'HomePage',
    component: () => import('./path/to/Component.vue'),
    meta: {
        requiresAuth: true
    },
    children: [
        {
            path: 'about',
            name: 'AboutPage',
            component: () => import('./path/to/Component.vue'),
        }
    ]

}
```

### Load Multiple Components in a single route
A template can be host to multiple named `<router-view>` components, & by simply replacing the string-based `component` property with a `components` object, we can load in as many components as our hearts desire. 
```js 
<!-- UserSettings.vue -->
<div>
  <h1>User Settings</h1>
  <NavBar />
  <router-view />
  <router-view name="helper" />
</div>
```
...and then...
```js
    components: {
        default: UserProfile,
        helper: UserProfilePreview
    }
```