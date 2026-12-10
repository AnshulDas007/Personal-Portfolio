# Portfolio architecture

```mermaid
flowchart LR
  Repo[Public project repositories] -->|Editorial review| Page[index.html]
  Page --> Browser[Visitor browser]
  Styles[design.CSS] --> Browser
  Legacy[Personal_Portfolio.html] --> Page
  Browser -->|Project and results links| Repo
```

The browser renders one HTML document containing sections, case-study evidence, navigation and a small inline script. CSS controls desktop and mobile layouts. The browser fetches external fonts and icons independently of the project data. The legacy page forwards existing bookmarks to the homepage.

Keeping project copy in HTML makes downloads and Pages deployments portable and avoids GitHub API quotas during visits. New repositories and changed metrics require an editorial update. The site exposes email and professional profile links. Project code and models run in their own repositories.
