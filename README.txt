BronchSim — deploy folder
-------------------------
Three files, all static, no server needed:
  index.html        (the app)
  airway.data.js    (flight path + labels)
  airway.model.js   (inlined 3D airway mesh)

To publish:
  1. Keep these three files together in one folder.
  2. Drag the folder onto https://app.netlify.com/drop  (or use Cloudflare Pages / GitHub Pages).
  3. Add your custom domain (bronchsimulator.com) in the host's dashboard and follow its DNS steps.
  4. HTTPS is issued automatically.

To update labels later: open the app, click "Edit labels", then "Export data",
and replace airway.data.js with the downloaded file.
