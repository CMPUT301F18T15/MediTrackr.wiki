# Feedback

### Issues
1. You should avoid hard coding the server name in your controller code,
as this is less maintainable in the face of a change to the database than using named constants
      1. Resolved this issue, server name is no longer hard coded.

2. There appears to be an inconsistency between some of the notes and the preface at the top:
      1. There should zero inconsistency, we preface that in the future we made decouple Bodylocation, which just so happened to occur 1 hour before the due date.

3. The scale of the image is rather poor, and negatively impacts readability
      1. The image is in PNG format, it is out of our control on how Github places the image in the markdown. Zooming in or 'clicking and dragging' the image onto a new tab will present the image in better quality.

4. Aggregation is supposed to be a parent-child relationship, so it does not really make sense to have both patients and care providers as aggregates of each other, as one needs to be the parent of the other. It is, I think, more accurate to treat caregivers as having patients (like teachers have many students), without the need for aggregating the caregivers with respect to students(although you can keep the multiplicity as 0..*)
     1. More clarification is necessary to rectify this issue. Dr.Hindle states in the online discussion board that they should be in a 'has a' relationship.

5. Behaviour of the expected classes could be sketched out here (add, has, deletion methods etc... for all of the containers)
     1. Very good point, we have added numerous list classes to the model, allowing us to use method calls such as "addPatient, deletePatient" etc.

6. It's good practice to have a test to make sure that your constructor initialized correctly, with all of the expected attributes
     1. We have implemented the testing of constructors.

