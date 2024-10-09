There are several approaches to developing and deploying web-mapping visualizations. These range from an immediate method using pure JavaScript and HTML, where entire libraries are loaded in the head of the page, to more contemporary methods employing frameworks like [React](https://react.dev/), [Angular](https://angular.io/), and [Vue.js](https://vuejs.org/). 
In this workshop, we are not going to use any of the above frameworks, but we will explore the use of [JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) that allow us import only the code (the module) we need, rather than entire libraries, helping in keeping a cleaner, more maintainable, and faster code.
We will be using [ViteJS](https://vitejs.dev/), a frontend build tool for web projects. ViteJS is designed to offer an instant server start and features on-demand file serving over native [ES modules](https://hacks1.wpenginepowered.com/2018/03/es-modules-a-cartoon-deep-dive/) eliminating the need for bundling during development. For production, it bundles code with [Rollup](https://rollupjs.org/), ensuring highly optimized static assets.

Let’s begin by creating a new folder on our system and opening it in `VSCode`: 
* from the top menu, select `Terminal -> New Terminal` 
* type `npm create vite@latest`

> [!NOTE]
> If [npm](https://docs.npmjs.com/about-npm) prompted to install `vite@latest` package, do proceed with the installation.

* Provide a name for the project, `ViteJS` will create a folder with the same name;
* Select the framework `Vanilla`;
* Select the variant `JavaScript`;

Navigate to the folder you just created, as instructed in the terminal, and run `npm install`. NPM will download the packages needed to run a basic version of ViteJS and a sample webpage. To see this in action, execute the command `npm run dev`. This will launch ViteJS in developer mode with a local server accessible from the local network at the address `http://localhost:5173/`. Open this address in any browser to see the webpage. The port number may differ if it is already in use by another service.

In addition to the basic packages, we now need to install some additional libraries that we will use in this workshop:

- `@deck.gl/core`
- `@deck.gl/carto`
- `maplibre-gl`
- `@deck.gl/layers`
- `@deck.gl/mapbox`

Exit the local server by pressing `CTRL+C` with the _Terminal_ on focus. We can download all of them in one go with the following command:

```console
npm install "@deck.gl/core" "@deck.gl/carto" maplibre-gl "@deck.gl/layers" "@deck.gl/mapbox" 
```

We are now ready to develop our web visualization. We might need to install additional packages later on, but the ones listed above provide a solid starting point.