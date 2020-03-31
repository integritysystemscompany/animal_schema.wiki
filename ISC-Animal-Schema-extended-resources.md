ISC Animal Schema resources are based on and extend, resources from the ICAR working group (https://github.com/adewg/ICAR/).
* Some ISC resources bear the same name as the ICAR class, but with an "isc" prefix. These resources are extended in the ISC Animal Schema. For example, **iscAnimalCoreResource.json** extends **icarAnimalCoreResource.json** with additional attributes.
* Some ISC resources are unique and have not yet been submitted to ICAR. For instance, **icarChangeOfOwnershipEventResource.json** is a new event resource, derived from the base **icarEventCoreResource.json**.

# Animal Resources
| Resource | Description | Extends |
| -------- | ----------- | ------- |
| **iscAnimalCoreResource.json** | Identity and life data for an animal. | **icarAnimalCoreResource.json** |

# Animal Registration and Movements
| Resource | Description | Extends |
| -------- | ----------- | ------- |
| **iscMovementArrivalEventResource.json** | Arrival of an animal at a location. | **icarMovementArrivalEventResource.json** |
| **iscMovementDeathEventResource.json** | Death of an animal. | **icarMovementDeathEventResource.json** |
| **iscMovementDepartureEventResource.json** | Departure of an animal from a location. | **icarMovementDepartureEventResource.json** |
| **iscMovementRegistrationEventResource.json** | Registration of a new or found animal. | **icarMovementRegistrationEventResource.json** |
| **iscMovementRetagEventResource.json** | Replacement of an animal's tag. | - |
| **iscChangeOfOwnershipEventResource.json** | Sale and purchase of an animal (as distinct from a movement). | - |

# Animal Health Diagnosis and Treatment
| Resource | Description | Extends |
| -------- | ----------- | ------- |
| **iscDiagnosisEventResource.json** | Diagnosis of an animal's health issue. | - |
| **iscTreatmentEventResource.json** | Treatment of an animal with medicine and/or a procedure. | - |
| **iscTreatmentProgrammeEventResource.json** | Describes a course of treatments for one or more diagnoses. | - |

# Weight and Score Events
| Resource | Description | Extends |
| -------- | ----------- | ------- |
| **iscWeightEventResource.json** | A weight observation for an animal. | **icarWeightEventResource.json** |
| **iscMuscleScoreEventResource.json** | A muscle score observation for an animal (MLA scoring scheme). | - |
| **iscFatScoreEventResource.json** | A fat score observation for an animal (AUS-MEAT/MLA scoring schemes). | - |
| **iscFrameScoreCattleEventResource.json** | A cattle frame score observation (numeric, MLA scheme). | - |
| **iscFrameScoreSheepEventResource.json** | A sheep frame score/size observation (alphabetic, MLA scheme). | - |
| **iscConditionScoreEventResource.json** | Body condition score observation based on a species-specific guide. | - |

