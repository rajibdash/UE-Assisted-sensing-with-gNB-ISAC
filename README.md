# UE Assisted sensing with gNB (ISAC)
End-to-end sensing architecture, extended with assisting UEs. General understanding and guide to learn this sensing architecture.

The detailed technical overview is in [docs/isac_ue_assisted_sensing.md](docs/isac_ue_assisted_sensing.md). Supporting diagrams are in [`assets/diagrams/`](assets/diagrams/), and reference papers are in [`docs/references/`](docs/references/). See [REPOSITORY_STRUCTURE.md](REPOSITORY_STRUCTURE.md) for the repository tree.

**Note:** that the cellular industry also talks about UE-based sensing. 
* This is when the UE is in control and capable of sensing, in UE mono-static sensing, or possibly in collaboration with other UEs (UE-UE bi-static or multi-static sensing).

**UE assistance architecture**</br>

  The architecture of network based sensing was described in the Ericsson Technology Review article as direction, Sensing in 6G: Usecases and architecture. 
  In this architecture, the __sensing client__ requests the sensing service from the network/gNB, for example in a certain area. The network/gNB  authorizes 
  the request, applies relevant policies, for example area restrictions, and creates a workflow for the requested sensing service. Based on the workflow, 
  the __Core Network(CN)__ requests the RAN to perform sensing measurements in a certain target sensing area. The RAN maps this target sensing area into one 
  or more sensing measurements, where each sensing measurement uses a set of base stations that are likely to have LoS of the same geographical area. Hence, 
  for geographically larger target sensing areas, the RAN will have to break the request down into multiple measurements, each executed using a set of base 
  stations in any of the sensing modes (as decided by the RAN).


### References
* https://www.ericsson.com/en/blog/2026/6/sensing-architecture-in-6g-when-using-assisting-ues
