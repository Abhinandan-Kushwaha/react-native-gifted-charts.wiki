## The origin and evolution of Gifted Charts

Gifted Charts originated as an experimental proof of concept (POC) aimed at crafting charts for React Native with specific features that were not viable using contemporary libraries. The library garnered praise from the developer community for its simplicity and extensive customization capabilities. The influx of feature requests and suggestions from enthusiastic developers contributed to the library's evolution into one of the most robust charting tools in React Native. Over time, the library matured like fine wine, growing stronger while maintaining its simplicity and intuitiveness. It represents a refined fusion of native UI elements and SVG, harnessing seamless animations and interactions from native components while employing SVG for chart rendering.

Soon, the community expressed a clear desire to extend the library's compatibility to ReactJS for web applications, marking the inception of the next chapter: [react-gifted-charts](https://github.com/Abhinandan-Kushwaha/react-gifted-charts).
<p align="center" margin=50>
<img src="https://github.com/user-attachments/assets/7b4c7e06-9a5c-44b3-8569-9a236b54035e" height=700 />
</p>

To leverage the existing infrastructure and logic from _react-native-gifted-charts_, I abstracted the mathematical and logical components into a separate library named [gifted-charts-core](https://www.npmjs.com/package/gifted-charts-core). This core functionality could now serve both React and React Native environments. Additionally, I ensured that the code for rendering charts on the web should be the same as that of mobile applications.

<p align="center" margin=50>
<img src="https://github.com/Abhinandan-Kushwaha/react-native-gifted-charts/blob/master/docs/dev/gifted-charts-architecture.drawio.svg" />
</p>

To know more about the architecture and working of the library read the [dev docs here](https://github.com/Abhinandan-Kushwaha/react-native-gifted-charts/blob/master/docs/dev/index.md) 

Gifted Charts thus became the pioneering charting library capable of rendering native charts for both mobile and web platforms _**using identical code**_. Primarily designed for mobile applications, it guarantees uncompromised quality and smoothness in chart rendering on mobile devices.

Currently, the web framework, [React Gifted Charts](https://www.npmjs.com/package/react-gifted-charts), is available as a beta release. I would suggest against using React Gifted Charts for web applications **unless** it is complemented by a mobile app or with future mobile integration plans. Superior charting libraries exist for web development. Gifted Charts shines brightest in mobile projects or endeavours spanning both mobile and web platforms.
