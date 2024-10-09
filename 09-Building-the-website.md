We can now build and publish the web visualisation as an actual website. As we are using some features that are not supported by older browsers (e.g. `top-level-await` Internet Explorer) we need to tell `ViteJS` to ignore certain errors.

In the main folder of the project, create a new file named `vite.config.js`

```js
export default ({
  esbuild: {
    supported: {
      'top-level-await': true
    },
  },
  base: '',
  // plugins: [
  //   basicSsl() //not needed in production
  // ]  
});
```

We can now run the command `npm run build`. If the local server is running, stop it using `CTRL+C` or `Option+C`

`ViteJS` will create a new `dist` folder that contains the built website. To test it locally, we can use the command `npm run preview`.

>[!NOTE]
> If you are deploying to `https://[USERNAME].github.io/`, or to a custom domain through GitHub Pages (e.g. `www.example.com`), set base to '/'. Alternatively, you can remove base from the configuration, as it defaults to '/'. 
If you are deploying to `https://[USERNAME].github.io/[REPOSITORY]/` (e.g. your repository is at `https://github.com/[USERNAME]/[REPOSITORY]`), then set base to `/[REPOSITORY]/`.