## Description

Soyuz application is described by sojuzAppShema file contains events, templates and blocks

                                                ┌─────────────────┐
                                                │    APP SHEMA    │
                                                └─────────────────┘
                                               ╱         │         ╲
                                              ╱          │          ╲
                            ┌─────────────────┐ ┌─────────────────┐ ┌───────────────────┐
                            │ EVENTS LIST     │ │ TEMPLATES LIST  │ │ BLOCKS LIST       │
                            └─────────────────┘ │ (with blocks as │ │ (for loader only) │
                                                │ inner elements) │ └───────────────────┘     
                                                └─────────────────┘ 
## Events

Events list available to application 

## Templates

Events list available to application

## Blocks list

Blocks list inserted to existed templaes. For examle block (button) from list could be insert to existing footer 

## sojuzAppShema boilerplate

```
{
  "name": "Application name",
  "description": "App description (not required),
  "version": "0.1",
  "dependencies":["dependent_app_slug"],
  "type": "plugin",
  "plugin_slug": "your-application-unique-slug",
  "events": [],
  "pages": [],
  "blocks": []
}
```
## Working examples
https://github.com/Soyuz-project/App-templates