<p align="center">
<img src="https://github.com/SEARCHlaboratory/visualchg/blob/236bb24fd24c5777c4604556e400369ab294d7d9/public/media/VisualCHG%20Logo.png?raw=true" width="600" alt="VisualCHG">
</p>

[![Read the Docs](https://img.shields.io/readthedocs/constrainthg?link=https%3A%2F%2Fconstrainthg.readthedocs.io%2Fen%2Flatest%2Findex.html)](https://constrainthg.readthedocs.io/en/latest/)
[![Build](https://img.shields.io/github/actions/workflow/status/SEARCHlaboratory/visualchg/static.yml)](https://visualchg.searchlaboratory.org)
[![GitHub Release](https://img.shields.io/github/v/release/SEARCHlaboratory/visualchg)](https://github.com/SEARCHlaboratory/visualchg/releases)
[![Go to application](https://img.shields.io/badge/Use_VisualCHG-blue)](https://visualchg.searchlaboratory.org)

VisualCHG is an open-source playground for viewing, building, editing, and simulating constraint hypergraphs. As such it provides a GUI for most of the functions of [ConstraintHg](https://constrainthg.readthedocs.io/en/latest/index.html). VisualCHG is  as a client-side web app available at [visualchg.searchlaboratory.org](https://visualchg.searchlaboratory.org).

*Warning: VisualCHG was primary created using generative AI as a research exercise. It is intended to assist exploration of constraint hypergraphs rather than be used for rigorous modeling. Because of this motivation, VisualCHG is aimed at smaller, lightweight functions. Heavy memory use can cause the app to crash, losing all of your data.*

![Example of VisualCHG in the browser](./public/media/example.png)

# Use
To use go to [visualchg.searchlaboratory.org](https://visualchg.searchlaboratory.org), which is synced with the latest version of the app.

## Basic Instructions
The application includes several demos that you can load to see a working constraint hypergraph. It is recommended to start with one of these to see how the software works. As you explore the software for the first time, make use of the information tooltips (demarcated by an ℹ icon in a circle) that explain the various features.

If you are unsure of how to build a constraint hypergraph or have questions about the underlying theory, check out the [documentation for ConstraintHg](https://constrainthg.readthedocs.io/en/latest/index.html) which includes several [guides](https://constrainthg.readthedocs.io/en/latest/tutorial/tutorial.html) on the subject.

A note of advice: constraint hypergraphs are not really a visual tool, they're a mathematical framework. Although VisualCHG allows you to arrange the hypergraph visually, you'll likely find most of its value in organizing your hypergraph, showing you the node connections, and quickly editing properties. The "visual" part of VisualCHG is really pretty secondary to that.

## Building Locally
If you'd like to build the application locally, you can do so using Node.js (by calling `npm run dev`). It's assumed that if you want to do this that you already know how to use Node.js.

# Communication and Issues
This project is maintained under the auspices of the ConstraintHg development team. Consequently, if you have a question or want to discuss it in some way, please discuss them on the [ConstraintHg discussion board](https://github.com/jmorris335/ConstraintHg/discussions). There you can use the [VisualCHG channel](https://github.com/jmorris335/ConstraintHg/discussions/categories/visualchg) to discuss this editor.

You are also welcome to open issues, though we note that this project receives secondary consideration after ConstraintHg. If you need an issue fixed, either write the solution yourself or be prepared to wait a little bit.

You can also reach out directly to the authors via the methods listed on the ConstraintHg [contact page](https://constrainthg.readthedocs.io/en/latest/about/contact.html).

# License
VisualCHG is open-source software licensed under the MIT License. As such you are free to use this software in any way, including commercially, though you are not allowed to remove the license or copyright. For the official terms, see the [license](./LICENSE).

**We'd appreciate hearing if you used this for something helpful. Let us know by contacting us via our [discussion board!](https://github.com/jmorris335/ConstraintHg/discussions/categories/visualchg)**

Author: [John Morris](https://github.com/jmorris335)



