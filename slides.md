---
theme: default
colorSchema: dark
title: DaVinci Resolve for iPad
info: |
  Workshop: DaVinci Resolve auf dem iPad
aspectRatio: 4/3
canvasWidth: 1024
transition: slide-left
drawings:
  persist: false
fonts:
  sans: Inter
  mono: JetBrains Mono
exportFilename: davinci-resolve-ipad
layout: cover
class: cover-slide
---

<div class="resolve-stripes"><span /><span /><span /><span /></div>

# DaVinci Resolve<br><span class="accent">for iPad</span>

Videoschnitt und Color Grading am iPad

<div class="meta">Rafael Starman · 17.10.2026</div>

<!--
Notizen: Begrüßung, kurz vorstellen, Ablauf des Workshops.
-->

---

# Was ist Blackmagic Design?

<div class="grid grid-cols-2 gap-10 items-center mt-6">
<div>

- **Kameras**
- **Live-Produktion (ATEM)**
- **DaVinci Resolve**
- **Hardware-Panels**

</div>
<div class="flex flex-col items-center gap-6">
  <a href="https://www.blackmagicdesign.com/" target="_blank" rel="noopener" class="image-link">
    <img src="/images/blackmagic.jpg" class="screenshot" alt="Webseite von Blackmagic Design">
  </a>
  <LinkButton href="https://www.blackmagicdesign.com/">Webseite öffnen</LinkButton>
</div>
</div>

<!--
Notizen: Die Webseite lässt sich nicht einbetten (Blackmagic verbietet iframes).
Button öffnet sie in einem neuen Safari-Tab – danach zurück zum Folien-Tab.
Tippen auf den Screenshot öffnet ebenfalls die Webseite.
-->

---

<div class="phases">

<!-- Phase 1 (Klick 0–1): DaVinci Resolve → Mac/PC und iPad. Klick 2 blendet alles langsam aus. -->
<div v-click.hide="2" class="phase phase1">

<div class="flex flex-col items-center">
  <img src="/images/davinci-resolve-logo.png" class="resolve-logo" alt="DaVinci Resolve Logo">
  <h1 class="resolve-title">DaVinci Resolve</h1>
</div>

<div class="stage">

<!-- Startansicht: Foto vom alten DaVinci Resolve, verschwindet beim Klick -->
<div v-click.hide="1" class="stage-layer flex justify-center">
  <img src="/images/hero-lg.jpg" class="stage-photo" alt="DaVinci Resolve am Schnittplatz mit Monitoren und Panels">
</div>

<!-- Nach dem Klick: läuft automatisch ab – links Pfeil → PC → Liste, dann rechts Pfeil → iPad → Liste -->
<TreeReveal :at="1" class="stage-layer platforms">
  <svg class="arrows" viewBox="0 0 912 100">
    <path class="arrow-line left" pathLength="1" d="M456 0 V34 H238 Q218 34 218 54 V86" />
    <path class="arrow-head left" d="M208 84 L218 100 L228 84 Z" />
    <path class="arrow-line right" pathLength="1" d="M456 0 V34 H674 Q694 34 694 54 V86" />
    <path class="arrow-head right" d="M684 84 L694 100 L704 84 Z" />
  </svg>
  <div class="grid grid-cols-2 gap-10">
<div class="platform left">
  <mdi-desktop-tower-monitor class="platform-icon" />
  <div class="platform-label">Mac / PC</div>

- Mehr "Pages": Media, Cut, Edit, Fusion, Color, Fairlight, Deliver

</div>
<div class="platform right">
  <mdi-tablet-ipad class="platform-icon ipad-origin" />
  <div class="platform-label ipad-origin">iPad</div>

- Photo, Cut, Color und Delivery Page

</div>
  </div>
</TreeReveal>

</div>

</div>

<!-- Phase 2 (Klick 2): iPad-Icon fliegt nach oben, dann Kostenlos / Studio. Klick 3 blendet aus. -->
<div v-click="[2, 3]" class="phase phase2">

<div class="flex flex-col items-center">
  <mdi-tablet-ipad class="tree-root-icon fly-icon" />
  <h1 class="resolve-title fly-label">iPad</h1>
</div>

<div class="stage">

<!-- Nach dem Flug automatisch: links Kostenlos, dann rechts Studio -->
<TreeReveal :at="2" :duration="8000" class="stage-layer platforms after-fly">
  <svg class="arrows" viewBox="0 0 912 100">
    <path class="arrow-line left" pathLength="1" d="M456 0 V34 H238 Q218 34 218 54 V86" />
    <path class="arrow-head left" d="M208 84 L218 100 L228 84 Z" />
    <path class="arrow-line right" pathLength="1" d="M456 0 V34 H674 Q694 34 694 54 V86" />
    <path class="arrow-head right" d="M684 84 L694 100 L704 84 Z" />
  </svg>
  <div class="grid grid-cols-2 gap-10">
<div class="platform left">
  <mdi-gift-outline class="platform-icon" />
  <div class="platform-label">Kostenlos</div>

</div>
<div class="platform right studio">
  <mdi-creation class="platform-icon" />
  <div class="platform-label">Studio <span class="price">99,99 €</span></div>

+ KI-Tools <span class="ki-list">(Magic Mask, Voice Isolation, Super Scale, Untertitel von Audio, Audio Transcription, Smart Reframe)</span>

</div>
  </div>
</TreeReveal>

</div>

</div>

<!-- Phase 3 (Klick 3): iPad fliegt zurück, DaVinci Resolve Studio – Mac/PC ≠ iPad -->
<div v-click="3" class="phase phase3">

<div class="flex flex-col items-center p3-fade">
  <img src="/images/davinci-resolve-logo.png" class="resolve-logo" alt="DaVinci Resolve Logo">
  <h1 class="resolve-title">DaVinci Resolve <span class="accent">Studio</span></h1>
</div>

<div class="stage">
<div class="stage-layer platforms tree-done">
  <svg class="arrows p3-fade" viewBox="0 0 912 100">
    <path class="arrow-line left" pathLength="1" d="M456 0 V34 H238 Q218 34 218 54 V86" />
    <path class="arrow-head left" d="M208 84 L218 100 L228 84 Z" />
    <path class="arrow-line right" pathLength="1" d="M456 0 V34 H674 Q694 34 694 54 V86" />
    <path class="arrow-head right" d="M684 84 L694 100 L704 84 Z" />
  </svg>
  <div class="neq">≠</div>
  <div class="grid grid-cols-2 gap-10">
<div class="platform left">
  <mdi-desktop-tower-monitor class="platform-icon p3-fade" />
  <div class="platform-label p3-fade">Mac / PC</div>


</div>
<div class="platform right">
  <mdi-tablet-ipad class="platform-icon fly-back-icon" />
  <div class="platform-label fly-back-label">iPad</div>


</div>
  </div>
</div>
</div>

</div>

</div>

<!--
Notizen: Klick 1 – Foto weg, Mac/PC und iPad erscheinen.
Klick 2 – iPad fliegt nach oben, Kostenlos vs. Studio.
Klick 3 – iPad fliegt zurück: DaVinci Resolve Studio, Mac/PC ≠ iPad.
Fokus auf die KI-Tools (DaVinci Neural Engine). Live in Resolve zeigen: Magic Mask.
-->

---

# Übersicht

<div class="overview">
  <div></div>
  <div class="ov-col"><mdi-tablet-ipad class="ov-icon" />iPad</div>
  <div class="ov-col"><mdi-desktop-tower-monitor class="ov-icon" />Mac / PC</div>

  <div class="ov-row"><img src="/images/davinci-resolve-logo.png" class="ov-logo" alt=""><span>DaVinci Resolve</span></div>
  <div class="ov-cell">
    <div class="ov-price">KOSTENLOS</div>
    
  </div>
  <div class="ov-cell">
    <div class="ov-price">KOSTENLOS</div>
  </div>

  <div class="ov-row"><img src="/images/davinci-resolve-logo.png" class="ov-logo" alt=""><span>DaVinci Resolve<br><span class="accent">Studio</span></span></div>
  <div class="ov-cell ov-studio">
    <div class="ov-price">99,99 €</div>
  </div>
  <div class="ov-cell ov-studio">
    <div class="ov-price">305.- €</div>
    <ul>
    <li>Einmalig, kein Abo</li>
    <li>zwei Rechner</li>
    </ul>
  </div>
</div>

<!--
Notizen: Zusammenfassung – welche Version auf welchem Gerät, was kostet sie, was kann sie.
-->

---

# DaVinci Resolve Schnittfenster

<div class="ce-overview">
  <div class="ce-words">
    <span class="ce-cut">Cut</span>
    <span class="ce-edit">Edit</span>
  </div>
  <svg class="ce-arrows" viewBox="0 0 912 590">
    <path class="ce-line" pathLength="1" d="M240 350 C240 440, 273 450, 273 536" />
    <polygon class="ce-head" points="264,534 282,534 273,549" />
    <path class="ce-line ce-l2" pathLength="1" d="M663 350 C663 470, 396 430, 396 536" />
    <polygon class="ce-head ce-l2" points="387,534 405,534 396,549" />
  </svg>
  <div class="ce-pagebar">
    <ShotSlot src="/images/pagebar-edit.png" />
  </div>
</div>

<!--
Notizen: Zwei Schnittfenster – Edit und Cut. Gewechselt wird über die Page Bar unten.
Foto: public/images/pagebar-edit.png
-->

---
clicks: 2
---

# Edit

<div class="ce-shot xfade">
  <div v-click.hide="1" class="xfade-layer"><ShotSlot src="/images/edit-screen.jpg" /></div>
  <div v-click="1" class="xfade-layer tl-stage" :class="{ split: $clicks >= 2 }">
    <div class="tl-box">
      <img class="tl-full" src="/images/edit-timeline.jpg" alt="">
      <div class="tl-part tl-bild"><div class="tl-label">Bild</div><img src="/images/edit-bild.jpg" alt=""></div>
      <div class="tl-part tl-ton"><img src="/images/edit-ton.jpg" alt=""><div class="tl-label">Ton</div></div>
    </div>
  </div>
</div>

<!--
Notizen: Edit-Seite. Klick 1: Timeline-Ausschnitt. Klick 2: Timeline teilt sich in Bild (oben) und Ton (unten).
Screenshots: public/images/edit-screen.jpg, public/images/edit-timeline.jpg, edit-bild.jpg, edit-ton.jpg
-->

---
clicks: 2
---

# Cut

<div class="ce-shot xfade">
  <div v-click.hide="1" class="xfade-layer"><ShotSlot src="/images/cut-screen.jpg" /></div>
  <div v-click="1" class="xfade-layer tl-stage" :class="{ split: $clicks >= 2 }">
    <div class="tl-box tl-box-labeled" style="aspect-ratio: 3060 / 1160">
      <img class="tl-full" src="/images/cut-timeline.jpg" alt="">
      <div class="tl-part shift" style="top: 25.86%; --dy: -10px"><img src="/images/cut-spur2.jpg" alt=""><span class="tl-tag" style="left: 77.06%; top: 73.21%">Bild</span><span class="tl-tag" style="left: 82.75%; top: 95.54%">Ton</span></div>
      <div class="tl-part shift" style="top: 64.48%; --dy: 10px"><img src="/images/cut-spur1.jpg" alt=""><span class="tl-tag" style="left: 88.17%; top: 25.33%">Bild</span><span class="tl-tag" style="left: 94.18%; top: 74.67%">Ton</span></div>
      <span class="tl-tag tl-track" style="top: calc(55.86% - 10px)">Spur 2</span>
      <span class="tl-tag tl-track" style="top: calc(77.41% + 10px)">Spur 1</span>
    </div>
  </div>
</div>

<!--
Notizen: Cut-Seite. Klick 1: Timeline. Klick 2: Spur 2 und Spur 1 werden getrennt.
Bilder: public/images/cut-screen.jpg, cut-timeline.jpg, cut-spur2.jpg, cut-spur1.jpg
-->

---

# Übersicht

<div class="overview ov-single">
  <div></div>
  <div class="ov-col"><mdi-tablet-ipad class="ov-icon" />iPad</div>
  <div class="ov-col"><mdi-desktop-tower-monitor class="ov-icon" />Mac / PC</div>

  <div class="ov-row"><img src="/images/davinci-resolve-logo.png" class="ov-logo" alt=""><span>Schnittfenster</span></div>
  <div class="ov-cell ov-pages">
    <div class="ov-price">Cut</div>
  </div>
  <div class="ov-cell ov-pages">
    <div class="ov-price">Cut</div>
    <div class="ov-price">Edit</div>
  </div>
</div>

<!--
Notizen: Am iPad gibt es nur die Cut-Seite, am Mac/PC Cut und Edit.
-->

---
layout: full
---

<!-- Cut – DaVinci Resolve am iPad: Titel + Startfenster. Klick 1 → Bild wird kleiner + erster Bereich,
     jeder weitere Klick → nächster Bereich (der vorherige verschwindet) -->
<div class="ui-tour" :class="{ small: $clicks >= 1 }">
  <div class="ui-title">
    <h1>Cut</h1>
    <p class="h1-sub">DaVinci Resolve am iPad</p>
  </div>
  <div class="shot">
    <img src="/images/DVR_Start.png" alt="Startfenster von DaVinci Resolve am iPad">
  </div>
  <div v-click="[1, 2]" class="ui-step first">
    <div class="region" style="left:232.0px;top:188.5px;width:560.0px;height:19.0px"></div>
    <svg class="ui-arrows" viewBox="0 0 1024 768"><path class="ui-arrow" pathLength="1" d="M512 198 V154" /><path class="ui-head" d="M506 164 L512 154 L518 164" /></svg>
    <div class="ui-label" style="left:50%;bottom:620px;transform:translateX(-50%);text-align:center;width:480px"><b>Menüleiste</b><span>Medien, Übergänge, Titel, Effekte, Keyframes – rechts Exportieren, Mixer, Inspektor</span></div>
  </div>
  <div v-click="[2, 3]" class="ui-step">
    <div class="region" style="left:232.0px;top:207.5px;width:179.2px;height:206.6px"></div>
    <svg class="ui-arrows" viewBox="0 0 1024 768"><path class="ui-arrow" pathLength="1" d="M322 325 L218 325" /><path class="ui-head" d="M228 319 L218 325 L228 331" /></svg>
    <div class="ui-label" style="right:814px;top:325px;transform:translateY(-50%);text-align:right"><b>Media Pool</b><span>Alle importierten Clips, Fotos und Audiodateien</span></div>
  </div>
  <div v-click="[3, 4]" class="ui-step">
    <div class="region" style="left:411.2px;top:207.5px;width:354.2px;height:206.6px"></div>
    <svg class="ui-arrows" viewBox="0 0 1024 768"><path class="ui-arrow" pathLength="1" d="M624 286 V259 H806" /><path class="ui-head" d="M796 253 L806 259 L796 265" /></svg>
    <div class="ui-label" style="left:814px;top:259px;transform:translateY(-50%)"><b>Viewer</b><span>Vorschau von Clip bzw. Timeline</span></div>
  </div>
  <div v-click="[4, 5]" class="ui-step">
    <div class="region" style="left:765.4px;top:207.5px;width:26.6px;height:206.6px"></div>
    <svg class="ui-arrows" viewBox="0 0 1024 768"><path class="ui-arrow" pathLength="1" d="M779 384 V376 H806" /><path class="ui-head" d="M796 370 L806 376 L796 382" /></svg>
    <div class="ui-label" style="left:814px;top:376px;transform:translateY(-50%)"><b>Audiopegel</b><span>Lautstärke-Anzeige</span></div>
  </div>
  <div v-click="[5, 6]" class="ui-step">
    <div class="region" style="left:232.0px;top:414.1px;width:560.0px;height:20.7px"></div>
    <svg class="ui-arrows" viewBox="0 0 1024 768"><path class="ui-arrow" pathLength="1" d="M322 424 L218 424" /><path class="ui-head" d="M228 418 L218 424 L228 430" /></svg>
    <div class="ui-label" style="right:814px;top:424px;transform:translateY(-50%);text-align:right"><b>Werkzeug- & Transportleiste</b><span>Schnittwerkzeuge, Wiedergabe, Timecode</span></div>
  </div>
  <div v-click="[6, 7]" class="ui-step">
    <div class="region" style="left:232.0px;top:434.9px;width:560.0px;height:127.5px"></div>
    <svg class="ui-arrows" viewBox="0 0 1024 768"><path class="ui-arrow" pathLength="1" d="M288 501 L218 501" /><path class="ui-head" d="M228 495 L218 501 L228 507" /></svg>
    <div class="ui-label" style="right:814px;top:501px;transform:translateY(-50%);text-align:right"><b>Timeline</b><span>Hier wird geschnitten: Clips anordnen, kürzen, verschieben</span></div>
  </div>
  <div v-click="7" class="ui-step">
    <div class="region" style="left:232.0px;top:562.4px;width:560.0px;height:17.2px"></div>
    <svg class="ui-arrows" viewBox="0 0 1024 768"><path class="ui-arrow" pathLength="1" d="M512 571 V614" /><path class="ui-head" d="M506 604 L512 614 L518 604" /></svg>
    <div class="ui-label" style="left:50%;top:620px;transform:translateX(-50%);text-align:center;width:520px"><b>Seitenleiste</b><span>Wechsel zwischen den Arbeitsbereichen (z. B. Schnitt, Farbe, Export)</span></div>
  </div>
</div>

<!--
Notizen: Ab hier die Cut-Seite am iPad im Detail. Startfenster zeigen. Klick 1: Bild wird kleiner, Menüleiste. Danach pro Klick ein Bereich:
Media Pool, Viewer, Audiopegel, Werkzeug- & Transportleiste, Timeline, Seitenleiste.
-->

---

# Projekt erstellen

<div class="project-home">
  <mdi-home />
</div>

<!--
Notizen: Über das Haus-Symbol rechts unten in der Seitenleiste in den Projektmanager, dort ein neues Projekt anlegen und benennen.
-->

---

# Import von Medien

<div class="mediapool-shot">
  <img src="/images/mediapool.png" alt="Media Pool von DaVinci Resolve am iPad mit Schaltfläche „Medien importieren“">
</div>

<!--
Notizen: Media Pool am iPad – über „Medien importieren“ Clips, Fotos und Audio aus der Fotos-App oder Dateien holen.
-->

---
layout: cover
class: cover-slide
---

<div class="resolve-stripes"><span /><span /><span /><span /></div>

# Übung <span class="accent">1</span>

<!--
Notizen: Erste Übung – Clips aufnehmen, Projekt anlegen, importieren und ordnen.
-->

---

# Übung 1

<div class="ex-grid">
<div>
  <div class="ex-head">4 Clips aufnehmen</div>
  <div class="ex-clip"><mdi-image-filter-hdr class="ex-icon c-blue" /><div><b>1× Totale</b><span>des ganzen Raums</span></div></div>
  <div class="ex-clip"><mdi-account class="ex-icon c-red" /><div><b>1× Halbnahe</b><span>einer Person</span></div></div>
  <div class="ex-clip"><mdi-hand-back-right class="ex-icon c-orange" /><div><b>1× Close-up</b><span>z. B. Hände</span></div></div>
  <div class="ex-clip"><mdi-keyboard class="ex-icon c-orange" /><div><b>1× Close-up</b><span>z. B. schreiben, tippen</span></div></div>
</div>
<div>
  <div class="ex-head">In DaVinci Resolve</div>
  <ol class="ex-steps">
    <li><b>Projekt erstellen</b><span>Name: <code>DOS_WORKSHOP_ÜBUNG_1</code></span></li>
    <li><b>Clips importieren</b></li>
    <li><b>Bins erstellen</b><span>CLIPS und TIMELINE</span></li>
    <li><b>Clips verschieben und Farben geben</b>
      <span><i class="dot c-blue"></i>Totale: Blau &nbsp; <i class="dot c-red"></i>Nahe: Rot &nbsp; <i class="dot c-orange"></i>Close-up: Orange</span></li>
  </ol>
</div>
</div>

<!--
Notizen: Links: was aufgenommen wird. Rechts: Arbeitsschritte in Resolve. Farben helfen später beim Finden der Einstellungsgrößen.
-->

---
layout: cover
class: cover-slide
---

<div class="resolve-stripes"><span /><span /><span /><span /></div>

# Fragen?

<div class="meta">Danke!</div>
