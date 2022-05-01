# Instruction and Goals

## Requirements overview

![ ](https://raw.githubusercontent.com/re-quest-team/request/dokumentation/first-uml-sketches/Mi2-4/uml_anwendung.png) 

## Quality goals

1. Maintainability: System should be expandable
2. Reliability: System should always be available
3. Performance efficiency: System should work with a lot of users

## Stakeholders

- Software architects/developers
  - want to build a MVP
  - need to learn typescript/javascript
  - want to pass software architecture course
- Felix Erdmann 
  - wants a MVP
  - wants to motivate young people to visit a museum 
- re:edu
  - want to get a MVP to make a product out of it

# Solution Strategy

- Implement the webserver by using next.js in mostly [JSX](https://reactjs.org/docs/introducing-jsx.html)
- using AWS Cognito and NextAuth.js for authentication 
- using Amazon RDS and Prisma for the database
- reliability -> using next.js, a very well established React framework
- performance efficiency -> switching over to next.js serverless down the road allows the webserver to do little to no computation

# Building Block View

![](https://raw.githubusercontent.com/re-quest-team/request/dokumentation/Sprint-1/Sprint-1.png)

The next.js app has 6 key directories that are visible in the diagram above.

The `pages` directory contains all the web pages that the user can access. Pages that should only be accessed while logged in have a `_middleware.ts` file in the respective directory.

To access the API, which is defined in the `api` folder, you access `example.com/api/api-function`.

The app will be split into two major parts: the studio part and the game part.  
  
# Authors

System architect:
- Felix Erdmann

Reviewer:
- Abtin Darbandy
- Adrian Prawda
- Denis Stocker
- Felix Lindenthal
- Konstantin Geiger
- Korbinian Wieser
- Michael Laule
- Maximilian Waidelich
- Nikola Pavlovic
- Thomas Rottenfußer