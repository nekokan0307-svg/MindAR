# Wings of Freedom AR

1. Unzip the package and upload its contents to the root of your GitHub Pages repository.
2. In Settings → Pages, choose Deploy from a branch and select your branch and /(root).
3. Open the published HTTPS URL directly in your phone browser. Tap **Start camera** and allow access.
4. Point the rear camera at the original picture used to create `targets.mind`. Print it or show it on a second screen. The tracker uses the first target in the file (index 0).

Keep `index.html`, `targets.mind`, and `wings_of_freedom-star-3056.glb` together. The page loads A-Frame and MindAR from external CDNs and needs an internet connection. To change the model placement, edit the `position`, `rotation`, and `scale` attributes on the model in `index.html`.
