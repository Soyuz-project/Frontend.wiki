## Description

Soyuz project is an application rendering engine described by shema. Shema contains a list of events and templates consisting of blocks, while Block is a rendered graphic component.
We call all the compounds contained in the shema as appscript.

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

Events is containers to execute app process separated into READABLE and WRITEABLE types. 

## Rendering

The application is rendered by the `DataFrame` component with link to READABLE event.


