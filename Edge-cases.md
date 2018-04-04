This page will contain edge cases and limitations of our API to determine the possible improvements of the system.

### Edge cases for the user stories
ID25: As a DG I want the system to gather, update and segment the road network and store it in the database.
* Updating road network must be done manually
* You cannot add only one road
____
ID28: As a DP I want the API to support production data as input.
* API supports data in the given format
*add format*
____
ID23: As a user of the system I want the production data to be correctly mapped to a road segment.
* Multiple road segments within offset can be mapped randomly. Offset should be small enough to match the correct road but big enough to cover the margin of error of the GPS.
* Multiple roads with same coordinates (bridge over road) can cause problems. Segment should know which road it previously belonged to and continue on the same segment when mapping.
* We do not track which side of the road that are being maintained, both sides are one segment.
____
ID24: As a user I want the system to check if new production data belongs to a road with already existing production data.
* Old data are removed and new data added. If only a part of the segment are maintained the whole segment will still be deleted and updated.

____
ID27: As a DG I want to be able to retreive the attributes of a given road segment.


### Possible improvements that are not handled
none