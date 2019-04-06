Supported File structure

1. Files with .groovy or .dsl  extensions are supported equally.
2. Named sub-directories under an object are evaluated in alphabetical order
3. A "properties/" directory can be added under any object (shown below only for resources and projects); and contain a file structure to represent a property sheet where a property is named after the file or directory (extension is ignored), and the value is the content.
4. the order below applies for the objects:

- *.groovy: any groovy file at the top will be evaluated
- resources
  - RES1
    - resource.groovy
    - properties/
- projects (or Projects)
  - PROJ1 
  - PROJ2
    - project.groovy
    - properties/
    - procedures
      - PROC1
        - procedure.groovy (read commands from steps typically)
    - environments
      - ENV1
        - environment.groovy
        - clusters
          - CL1
            - cluster.groovy
        - environmentTiers
          - ET1
            - environmentTier.groovy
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
        - stages
          - ST1
            - stage.groovy
            - tasks
              - TASK1
                - task.groovy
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
        - reportingFilters
          - RF1
            - reportingFilter.groovy
        - widgets
          - WID1
            - widget.groovy
- post (always proceed last, for example for runProcedure)
  - file1.groovy
  - file2.groovy

   
 