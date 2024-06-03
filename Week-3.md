# Bouwen ⚒

Ik ben bezig geweest met de feature "create a playlist" meer pleasurable te maken. Ik heb dit gemaakt volgens progressive enhancement en om het meer pleasurable te maken heb ik een transition toegevoegd bij het openen en sluiten van de overlay, de button wordt groen als de input valid is en er komt confetti wanneer je een image hebt toegevoegd. 

bron: https://www.nngroup.com/articles/theory-user-delight/#toc-hierarchy-of-user-needs-1

<img width="280" alt="image" src="https://github.com/lisavanmansom/pleasurable-ui/assets/143999685/2028240e-2432-44fb-8f97-7fbf7f5b45f8">

<img width="1439" alt="image" src="https://github.com/lisavanmansom/pleasurable-ui/assets/143999685/7686d241-0600-41ab-884f-2897b5175f67">

### CSS

CSS van de overlay en van de valid enhancement. Voor de overlay heb ik gebruikt gemaakt van :target en voor de valid enhancement heb ik gebruik gemaakt van :valid.
``` css

#playlist {
  opacity: 0;
  position: absolute;
  top: -1000px; /* Keep it at the top when open */
  right: 0;
  left: 0;
  height: 100vh;
  background-color: rgba(41, 41, 41, 0.95);
  text-align: center;
  transition: all 0.5s ease-in-out;
  -webkit-transition: all 0.5s ease-in-out;
  z-index: 999;
}

#playlist:target {
  position: fixed;
  opacity: 1;
  top: 0; /* Keep it at the top when open */
  right: 0;
  left: 0;
  text-align: center;
  background-color: rgba(41, 41, 41, 0.95);
  height: 100vh;
  transform: translateY(0);
  transition: all 0.5s ease-in-out;
  -webkit-transition: all 0.5s ease-in-out;
  z-index: 999;
}

.playlist form > div:last-of-type > button {
  border-radius: 0.5em;
  padding: 0.75em;
  padding-inline: 2em;
  box-shadow: 0 4px 7px rgba(0, 0, 0, 0.4);
  margin-top: 2em;
  box-shadow: 0px 4px 7px rgb(255 255 255 / 63%);
  border-top: 1px solid rgb(255 255 255 / 50%);
  margin-bottom: 1em;
}

#playlist-form:valid .submitButton {
  box-shadow: 0px 4px 7px rgb(30 255 89 / 63%);
  border-top: 1px solid rgba(83, 236, 44, 0.5);
}

```

### Javascript

De Javscript die ik gebruikt heb voor de image preview en van de confetti functie.
``` js 

// if javascript is working add the class "preview-enhanced"
button_preview.classList.add("preview-enhanced");

image_preview.addEventListener('change', function(event) {
  // Check if one or more files are selected
  if (event.target.files.length > 0) {
    // Create a temporary URL for the first selected file
    let src = URL.createObjectURL(event.target.files[0]);
    // Find the element with id 'image-preview'
    let preview = document.getElementById("image-preview");
    // Set the src attribute of the 'image-preview' element to the uploaded url
    preview.src = src;
    preview.style.display = "block";
    preview.style.height = "130px";
    
    // Start the function Confetti
    startConfetti();
  }
});

function startConfetti() {
  const canvas = document.getElementById('confetti-canvas');
  const ctx = canvas.getContext('2d');
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;

  const confettiCount = 150;
  const confetti = [];

  for (let i = 0; i < confettiCount; i++) {
    confetti.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height - canvas.height,
      r: Math.random() * 4 + 1,  // radius
      d: Math.random() * confettiCount,  // density
      color: `rgba(${Math.floor(Math.random() * 256)}, ${Math.floor(Math.random() * 256)}, ${Math.floor(Math.random() * 256)}, 0.7)`,
      tilt: Math.random() * 10 - 10,
      tiltAngleIncremental: Math.random() * 0.07 + 0.05,
      tiltAngle: 0
    });
  }

```

Ook heb ik toegevoegd dat als javascript enabled is dat dan de class "preview-enhanced" wordt toegevoegd en door de class is de knop zichtbaar.

``` js

// if javascript is enabled add the class "preview-enhanced"
button_preview.classList.add("preview-enhanced");

```

# Integreren ✈️

We hebben mijn pull request gemerged ['create playlist feature'](https://github.com/lisavanmansom/pleasurable-ui/pull/21).  

<img width="1293" alt="image" src="https://github.com/Patrickkhr/pleasurable-ui/assets/143999685/c8aafb19-4ede-44fd-8656-fefa09c3eaa2">

# Testen ✅ 

<img width="530" alt="image" src="https://github.com/Patrickkhr/pleasurable-ui/assets/143999685/ada2b5cf-d8e6-4582-82e0-8c94cc72b480">

