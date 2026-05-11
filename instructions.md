# Instructions pour personnaliser votre site web

## Comment ajouter votre photo de profil

1. Préparez votre photo de profil:
   - Idéalement une photo carrée ou que vous pouvez recadrer en carré
   - Format recommandé: JPG ou PNG
   - Résolution recommandée: au moins 500x500 pixels

2. Renommez votre photo en `profile.jpg` (ou modifiez le code HTML pour correspondre au nom de votre fichier)

3. Placez votre photo dans le dossier `images/` pour remplacer l'image placeholder

4. Si vous souhaitez utiliser un autre format d'image (comme PNG):
   - Ouvrez le fichier `index.html`
   - Trouvez la ligne avec `<img src="images/profile.jpg" alt="Ivan Lord" id="profile-photo">`
   - Changez l'extension pour correspondre à votre fichier (par exemple `profile.png`)

## Autres personnalisations

### Modifier les compétences et leurs pourcentages

1. Ouvrez le fichier `index.html`
2. Trouvez la section avec l'id "skills"
3. Pour chaque compétence, vous pouvez:
   - Changer le nom de la compétence dans `<div class="skill-name">HTML/CSS</div>`
   - Modifier le pourcentage dans `data-progress="80%"` et dans `<div class="skill-percentage">80%</div>`

### Ajouter vos propres projets

1. Dans le fichier `index.html`, trouvez la section avec l'id "projects"
2. Pour chaque projet, modifiez:
   - Le titre du projet (`<h3>Project One</h3>`)
   - La description (`<p>A brief description of your project</p>`)
   - Les liens vers le projet et le code source (`<a href="#" class="project-link">View Live</a>`)

### Personnaliser les couleurs

1. Ouvrez le fichier `styles.css`
2. Au début du fichier, trouvez les variables CSS dans le sélecteur `:root`
3. Modifiez les couleurs selon vos préférences:
   ```css
   :root {
       --primary-color: #6c63ff;    /* Couleur principale */
       --secondary-color: #f50057;  /* Couleur secondaire */
       /* autres variables */
   }
   ```

### Ajouter vos liens de réseaux sociaux

1. Dans le fichier `index.html`, trouvez la section avec la classe "social-links"
2. Remplacez les "#" par vos vrais liens:
   ```html
   <div class="social-links">
       <a href="https://github.com/votre-nom" class="social-icon"><i class="fab fa-github"></i></a>
       <a href="https://linkedin.com/in/votre-profil" class="social-icon"><i class="fab fa-linkedin"></i></a>
       <a href="https://facebook.com/votre-profil" class="social-icon"><i class="fab fa-facebook"></i></a>
   </div>
   ```
