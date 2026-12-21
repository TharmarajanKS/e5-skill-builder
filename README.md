# e5-skill-builder

E5 Dynamic Skill Builder – reusable n8n node templates

## Structure

```
e5-skill-builder/
│
├── node-templates/
│   ├── schedule-trigger/
│   ├── postgres/
│   ├── google-sheets/
│   ├── if/
│   ├── freshdesk/
│   └── http-request/
│
├── registry/
│   └── skills.json
│
└── README.md
```

- `node-templates/` holds reusable n8n node templates, one folder per node type.
- `registry/skills.json` lists the available skills and the template folder each skill uses.
