# **Welcome to the EC-DslDeploy wiki!**

## Overview

EC-DslDeploy is a plugin that allow you to deploy a full structure of DSL code on a ElectricFlow server.
It support the 2 types of syntax:

1. ":" with comma at end of each line

```
project "P1", 
  description: "Example of the : syntax",
  attribute1: "value1",
  ...,
{
}
```

1. "=" syntax with no comma

```
project "P1", {
  description= "Example of the = syntax"
  attribute1 "value1"
....
}

```

it supports the following [[file structure]].