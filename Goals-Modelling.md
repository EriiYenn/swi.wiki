# Goals modelling

This page will consist of 3 Goals Modelling strategies:
- I* (I-star)
- KAOS
- AND/OR Tree

## I* (I-star) modelling 
Within this modelling is shown dependency of End-customer on Energy provider with stable and efficient energy generation from solar panel system.

```mermaid
flowchart TD
  subgraph L [Legend]
  LT{{Task}}
  LG(Goal)
  LSG([Soft Goal])
  end

  CS{{Connection of Solar panel system to the grid}} --- | D | SCC(Signing contract with the customer)
  SCC(Signing contract with the customer) --- | D | SEEG(Stable & Efficient Energy Generation)

  subgraph EC [End Customer]
  SEEG(Stable & Efficient Energy Generation) --> | OR | SEB([Storing energy in in-place batteries])
  SEEG(Stable & Efficient Energy Generation) --> | OR | SEG([Storing energy in grid battery])
  SEB([Storing energy in in-place batteries]) --> | AND | DB{{Delivery of batteries to the location}}
  DB{{Delivery of batteries to the location}} --- B[Batteries]
  end
  
  subgraph EP [Energy Provider]
  CS{{Connection of Solar panel system to the grid}} --> | AND | AS(Assembly of Solar panel system)
  AS(Assembly of Solar panel system) --> | AND | DS{{Delivery of Solar panel system}}
  AS(Assembly of Solar panel system) --> | AND | OE{{Optimization of energy circuits}}
  DS{{Delivery of Solar panel system}} --- S[Solar panel system]
  OE{{Optimization of energy circuits}} --- E[Energy circuits]
  end
```

*Legend I-Star modelling v1 can be found [here](https://upload.wikimedia.org/wikipedia/commons/thumb/0/05/Istar-notation.png/512px-Istar-notation.png)*

*Example can be found [here](https://www.researchgate.net/figure/An-example-of-a-Strategic-Rationale-model-showing-the-meaning-of-the-various-dependencies_fig2_261302308)*

## KAOS modelling
This modelling describes basic meeting with a stakeholder

**NEMA TO BYT SEKVENCE** - pouze rozvrh cilu atd.

```mermaid
flowchart BT
  subgraph L [Legend]
  LA{{Agent}}
  LG[/Goal/]
  end

  subgraph G [Goal Model]
  GT{{Technician}} --- r1(( ))
  r1(( )) --> GCS[/Achieve - Contact stakeholder about meeting/]
  GCS[/Achieve - Contact stakeholder about meeting/] --- a1(( ))
  a1(( )) --> GSI[/Achieve - Stakeholder Informed/]
  GSI[/Achieve - Stakeholder Informed/] --- a2(( ))
  a2(( )) --> GPP[/Achieve - Prepare meeting place/]
  GPP[/Achieve - Prepare meeting place/] --- a3(( ))
  a3(( )) --> GM[/Achieve - Meeting Conducted/]

  GT{{Technician}} --- r2(( ))
  r2(( )) --> GR[/Achieve - Create first Requirements/]
  GM[/Achieve - Meeting Conducted/] --- a4(( ))
  GR[/Achieve - Create first Requirements/] --- a4(( ))
  a4(( )) --> GD[/Achieve - Discuss changes/]
  
  GPM{{Project Manager}} --- r3(( ))
  r3(( )) --> GA[/Achieve - Agenda is created/]
  GA[/Achieve - Agenda is created/] --- a5(( ))
  a5(( )) --> GMP[/Maintain - Participants list is known/]
  GMP[/Maintain - Participants list is known/] --- a2(( ))
  end
```

*Legend for KAOS modelling can be found [here](https://www.researchgate.net/publication/220946544/figure/fig3/AS:305671565266961@1449889188821/Basic-constructs-of-the-KAOS-framework-for-modelling-goals-and-assigning-agents.png)*

## AND/OR Tree modelling
This modelling shows simple structure of requirements for solar panel installation

```mermaid
%%{ init : { "flowchart" : { "curve" : "stepAfter" }}}%%
flowchart TD
  p1(( ))
  p2(( ))
  p3(( ))

  SPS(Solar Panel System) --- | OR | p1
  SPS(Solar Panel System) --- | AND | p2

  p1 --- B(Batteries)
  p1 --- CG(Connection to Grid)

  p2 --- SPG(Solar Panels Grid)
  p2 --- TR(Technical Revision)

  SPG(Solar Panels Grid) --- | AND | p3

  p3 --- SP(Solar Panel)
  p3 --- SPC(Solar Panel Case)
  p3 --- CS(Consecutive Sunlight)
```