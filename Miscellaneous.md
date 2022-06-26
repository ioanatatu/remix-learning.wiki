This page is a collection of various information that might help you during the development work. Feel free to contribute, should you encounter information you wish you had received at the beginning of the project as part of the onboarding.



## **Working with SVGs:**
1. export the SVG from figma
2. optimise it with  https://jakearchibald.github.io/svgomg
3. convert it to react component with https://svg2jsx.com/ or https://react-svgr.com/playground/?native=true

_Note: the converted SVGs do not have the `viewBox` attribute in the <Svg/> tag. Make sure to get the correct dimensions from figma ('0 0 width height') and add them to the <Svg/> tag. This will allow resizing of SVG by using the `size` prop._

## **Reset onboarding section inside the app:**

Onboarding screens are shown only once. If you have to work on them after you already clicked through this section, you will need to reset the onboarding:
- in `src>containers>CDCSync>index` destructure `resetOnboarding` from `useOnboarding()` and call it like in line 11

![image](https://user-images.githubusercontent.com/37593571/175831524-277e5305-e296-4ac4-ab6b-ad6c8f718606.png)


## **Temporarily disable warnings:**

-in the root folder in `index.js` add `console.disableYellowBox = true;`


