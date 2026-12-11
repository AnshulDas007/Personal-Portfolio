# Portfolio architecture

```mermaid
flowchart LR
  Repo[Public project repositories] -->|Editorial review| Page[index.html]
  Page --> Browser[Visitor browser]
  Styles[design.CSS] --> Browser
  Assets[Local WebP portrait and Manrope font] --> Browser
  Legacy[Personal_Portfolio.html] --> Page
  Browser -->|Project and results links| Repo
```

The browser renders one HTML document containing sections, case-study evidence, navigation and a small inline script. CSS controls desktop and mobile layouts. A local WebP provides the portrait. CSS draws the circular frame and the translucent navigation pill, using a solid fill in browsers without backdrop blur. A local variable font supplies the type weights. The featured project uses native HTML meters and visible counts for its comparison. Native anchors work without scripts. Intersection observers mark the current navigation link and trigger one-time entrance animations when visitors allow motion. The legacy page forwards existing bookmarks to the homepage.

Keeping project copy in HTML makes downloads and Pages deployments portable and avoids GitHub API quotas during visits. New repositories and changed metrics require an editorial update. The site exposes email and professional profile links. Project code and models run in their own repositories.
