# Object Models

## User

### Details
User class is out in code representation of our users. Users will be able to be assigned task to work on.

### Properties
+ `Role`
+ `Name `
+ `Email`
+ `Task`
+ `ID`

## Project

### Details
Project is the overall goal to be accomplished. It contains all relevant information necessary to complete a goal step by step.

### Properties
+` Name`
+ `List<Sprint>`
+ `Requirements`
+ `Description`
+ `ID`

## Sprint

### Details
Sprints are periods of time for which a specific set of tasks is attempted to be completed.

### Properties
+ `Name`
+ `Date`
+ `Requirements`
+ `Description`
+ `Backlog`
+ `ID`


## Backlog

### Details
Backlog is a set of task. It will contain all steps to complete a sprint.

### Properties
+ `List<Task>`
+ `ID`

## Task

### Details
A Task is an individual step to completing a sprint.
 
### Properties
+ `Name`
+ `Description`
+ `Requirements`
+ `Boolean`
+ `List<Step>`
+ `User`
+ `ID`

## Step

### Details
Steps are optional increments labeled to complete a task.

### Properties
+ `Name`
+ `Description`
+ `Boolean`
+ `ID`