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


## AND/OR Tree modelling