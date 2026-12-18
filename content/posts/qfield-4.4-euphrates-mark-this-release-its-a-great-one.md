---
source: "blog"
title: "QField 4.4 “Euphrates”: Mark this release, it’s a great one"
date: "2026-12-17T00:07:00+0000"
link: "https://qfield.org/blog/2026/12/17/qfield-4.4-euphrates-mark-this-release-its-a-great-one/"
draft: "false"
showcase: "planet"
subscribers: ["qfield"]
author: "QField"
tags: ["releases", "highlights", "qfield", "qgis.org"]
languages: ["en_gb"]
available_languages: ["en_gb"]
---

<p>A new version of QField has made its way into app stores just in time for the holidays. This one is packed with new features, including some long requested improvements and functionality that open doors to fresh possibilities while in the field.</p>
<h2 id="main-highlights">Main highlights</h2>
<p><img alt="" src="/img/subscribers/qfield/qfield-4.4-euphrates-mark-this-release-its-a-great-one/qfield-44-splash.webp"/></p>
<h3 id="markups">Markups</h3>
<p>The star of this release is a new <strong>new markup framework allowing users to doodle lines, polygons, and points on top of the map</strong> canvas. These project-bound sketches – called markups in QField – are georeferenced, come with an editable description field, and are always available including on read-only projects and standalone datasets.</p>
<p>Individual markups are regrouped within collections managed in the side dashboard right above the layers tree. They can be toggled on and off and exported to GeoJSON. To know more about this functionality, head over to <a href="https://docs.qfield.org/fieldwork/data-collection/markups/" rel="noopener" target="_blank">the relevant documentation page</a>
.</p>
<h3 id="boosted-geofencing">Boosted geofencing</h3>
<p>Next up in our queue are two improvements to the preexisting geofencing feature.</p>
<p>On top of the haptic feedback <strong>when trespassing into a prohibited area, audio alerts are now available in the form of a simple alarm sound or an informative speech-driven narrative</strong> relying on the prohibited area’s display name. Both auditory and haptic feedback can be toggled when users and/or administrators are preparing projects in QGIS through the QFieldSync plugin.</p>
<p><img alt="" src="/img/subscribers/qfield/qfield-4.4-euphrates-mark-this-release-its-a-great-one/qfield-geofencing-settings.webp"/></p>
<p>In addition, users are now able to <strong>filter the geofencing areas layer allowing for context-driven prohibitions</strong>. This feature comes in super handy when using QField app-wide configurable variables or QFieldCloud details such as @cloud_username and [the brand new] @cloud_teams variables.</p>
<h3 id="qfieldcloud-enhancements">QFieldCloud enhancements</h3>
<p>As part of this new version, a ton of energy was poured into improving QFieldCloud attachments upload experience. On top of a number of stability and reliability improvements committed, <strong>users are now able to stay on top of their uploads through a brand new attachments history popup</strong> within the cloud project panel. The popup provides crucial logs of pending and processed uploads with success indicators.</p>
<p>Furthermore, the <strong>project folder view now attaches badges to items reflecting the synchronization status</strong> of project images, generated layout PDFs, markup collections, and more. It’s never been easier to spot content that has yet to be uploaded to QFieldCloud.</p>
<p><img alt="" src="/img/subscribers/qfield/qfield-4.4-euphrates-mark-this-release-its-a-great-one/qfieldcloud-attachments-upload-improvements.webp"/></p>
<p>Ever made a feature edit you immediately regretted? We’ve got you covered with this new version. You can now <strong>revert individual local changes made to a cloud project before uploading</strong> your work back to QFieldCloud.</p>
<p>Lastly, a new in-app sign up experience has simplified the registration process. If you have not yet tried QFieldCloud, it’s never been easier to <a href="https://app.qfield.cloud/" rel="noopener" target="_blank">get your free community account</a>
!</p>
<h3 id="digitizing-panel-and-feature-form-improvements">Digitizing panel and feature form improvements</h3>
<p>Many users have asked for this one: <strong>when starting digitizing, a new panel now shows the name and geometry type of the layer</strong> (or markup collection!) being worked on. Users can easily switch to another layer via its drop-down combo box. Newcomers and longtime users will both find it easier to use.</p>
<p><img alt="" src="/img/subscribers/qfield/qfield-4.4-euphrates-mark-this-release-its-a-great-one/qfield-digitizing-layer-panel.webp"/></p>
<p>Onto the feature form, this version offers an array of improvements and interoperability with QGIS including:</p>
<ul>
<li>Support for the <strong>unique value editor widget</strong> and the <strong>range editor widget’s dial mode</strong> as well as <strong>user-configurable color editor widget</strong> via the project colors presets;</li>
<li>Support for <strong>dynamic virtual field values while editing</strong>, taking into account individual attribute value changes;</li>
<li>Support for <strong>restraining the accepted file types – images, videos, audio clips, and other files – for attachment editor widgets</strong>.</li>
<li>Support for <strong>generating positioning subtitles while recording video clips</strong> through attachment editor widgets.</li>
</ul>
<h3 id="of-course-theres-more">Of course, there’s more</h3>
<p>This development cycle has received so many new features it was honestly hard to narrow things down to a few key highlights. Let’s go through a few more items:</p>
<ul>
<li>The <strong>3D map view has gained support for conducting measurements</strong> through the dedicated measurement tool and can now <strong>jump to a specific coordinate via the search bar</strong>;</li>
<li>Frequent travelers will enjoy <strong>new NTRIP settings profiles</strong> making it easy to switch between servers;</li>
<li>The <strong>QR code scanner now supports the presence of multiple codes within the same captured frame</strong> and allows for users to pick the right code; and</li>
<li>Ongoing tracking sessions will adopt the color of the associated vector layer symbol.</li>
</ul>
<p>As always, make sure you <a href="https://github.com/opengisch/QField/releases/tag/v4.4.0" rel="noopener" target="_blank">read the full changelog</a>
 to keep on top of everything else we’ve not covered here.</p>
<h2 id="euphrates-release-name">“Euphrates” release name</h2>
<p>The Euphrates is the longest river in Western Asia, running some 2,800 km from the Turkish highlands through Syria and Iraq to the sea. Dams and irrigation schemes along its course have changed it in ways that are still being measured: reservoirs lose water to evaporation, salinity has risen in Iraq, and the Mesopotamian Marshes and species like the endangered Euphrates softshell turtle are under pressure. Climate change adds to it, and in 2021 Iraq’s Ministry of Water Resources warned that the river could dry out by 2040. The rising reservoirs have also flooded archaeological sites from Zeugma to Jerf el Ahmar, many of them documented in international salvage campaigns just before they went under water.</p>
<p>At OPENGIS.ch, we see the Euphrates as a reminder that understanding a river shared by multiple countries, and everything it holds, starts with careful documentation on the ground, often in places that are remote or sensitive. That is what QField is built for.</p>
<p>Happy field mapping!</p>
