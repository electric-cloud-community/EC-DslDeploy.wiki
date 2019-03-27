Supported File structure

1. Files with .groovy or .dsl  extensions are supported equally.
2. Named sub-directories under an object are evaluated in alphabetical order
3. the order below for the objects applies

- *.groovy: any groovy file at the top will be evaluated
- projects (or Projects)
  - PROJ1 
  - PROJ2
    - project.groovy
    - procedures
      - PROC1
        - procedure.groovy (read commands from steps typically)
    - environments
      - ENV1
        - environment.groovy
    - components (componentTemplates)
      - COMP1
        - component.groovy
    - applications
      - APP1
        - application.groovy
    - services
      - SERV1
        - service.groovy
    - pipelines
      - PIPE1
        - pipeline.groovy
    - releases
      - REL1
        - release.groovy
    - catalogs
      - CAT1 
        - catalog.groovy
        - catalogItems
          - ITEM1 (the catalogName is inherited in the  catalogItems files)
            - catalogItem.groovy 
    - reports
      - REP1
        - report.groovy
    - dashboards
      - DASH1
        - dashboard.groovy
        - widgets
          - WID1
            - widget.groovy

   
 