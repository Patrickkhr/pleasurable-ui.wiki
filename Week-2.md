# Bouwen ⚒

Ik ben begonnen met het maken van de feature "create a playlist" als je klikt op de knop playlist toevoegen komt er een overlay in beeld waarbij je je nieuwe playlist een naam en afbeelding kan geven en als je dat hebt gedaan kan je klikken op create playlist. Ik heb dit gemaakt volgens PE en om het pleasurable te maken heb ik een transition toegevoegd bij het openen en sluiten van de overlay en ga ik confetti toevoegen als je een afbeelding hebt geupload en wordt de knop groen als je een naam hebt ingevuld.

Wanneer er een playlist gemaakt wordt moet de playlist met de gekozen naam en afbeelding worden toegevoegd aan het lijstje met playlists maar hier ben ik nog niet aan toe gekomen.

<img width="145" alt="image" src="https://github.com/lisavanmansom/pleasurable-ui/assets/143999685/268bd5b9-3900-4f26-8a5e-aced6a52f78f">

<img width="1440" alt="image" src="https://github.com/lisavanmansom/pleasurable-ui/assets/143999685/08811756-0327-465a-b2f5-8ff9b44c626a">

``` ejs

            <article>
                <div class="add-playlist">
                    <a href="#playlist">
                        <%- include('./partials/svg-plus') %>
                        <h5>Create a playlist!</h5>
                        <p>Add your favourite stories in one playlist</p>
                    </a>
                </div>
            </article>

            <div id="playlist" class="playlist">
                <a href="#" class="close-playlist">X</a>
                <form id="playlist-form" method="post">
                    <h1>Choose a name for your playlist</h1>
                    <div>
                        <img hidden src="#" alt="Your image"  id="image-preview"> 
                        <input id="playlistName" type="text" required placeholder="Name playlist" name="NewPlaylists">
                        <canvas id="confetti-canvas"></canvas>
                    </div>
                    <div class="file-input">
                        <label for="file">Select image</p>
                        </label>
                        <input class="file" id="file" type="file" accept="image/*" />
                        <button class="submitButton">Create playlist</button>
                    </div>
                </form>
            </div>

```

#CSS

Voor de create playlist overlay heb ik gebruik gemaakt van :target 

``` css

#playlist {
  opacity: 0;
  position: absolute;
  top: -1000px;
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

```

### Javascript

De javscript voor de preview van de image

``` js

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

```

# Integreren ✈️

We hebben de pull request van lisa gemerged ['own-playlist section'](https://github.com/lisavanmansom/pleasurable-ui/pull/10).  
Mijn pull request: https://github.com/lisavanmansom/pleasurable-ui/pull/11

<img width="668" alt="image" src="https://github.com/Patrickkhr/pleasurable-ui/assets/143999685/df67c592-f7ce-43d3-a119-564a864d405f">