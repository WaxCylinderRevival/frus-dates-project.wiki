# Preparation

To work with the secondary dates review quick fixes, first verify your validation scenario is properly configured to accept both the frus.sch and dates-secondary-review.sch files.

1a. In GitHub, navigate to `hsg-project` as current repository and fetch any updates from origin.

![](https://user-images.githubusercontent.com/8484286/38890936-e24f0d30-4250-11e8-9b47-85c4cb9c124b.png)

1b. If you had oXygenXML open, please quit the program and then restart it to make sure any project changes took.

---

2a. In oXygenXML, move to the lefthand project pane, right click on `hsg-project/repos/frus/volumes"
  - Select `Validate`
  - Select `Configure Validation Scenario(s)...`


![](https://user-images.githubusercontent.com/8484286/38890002-3273687c-424e-11e8-8119-412a9c7e9e88.png)


2b. Under `Project`, select `FRUS TEI + Secondary Review of Dates`

![](https://user-images.githubusercontent.com/8484286/38890932-e010766c-4250-11e8-9cff-36911f8f003a.png)

2c. Select one, more than one, or all FRUS volumes to validate
  - Right-click and select `Validate` > `Validate with Schema`

![](https://user-images.githubusercontent.com/8484286/38891728-30c330d4-4253-11e8-8eca-2b5db6a32e39.png)

  - Choose `file:/.../repos/frus/schema/dates-only-secondary-review.sch`

![](https://user-images.githubusercontent.com/8484286/38891718-2b311c8a-4253-11e8-8df6-80322061bdbb.png)


2d. When you click on an error message in the batch validation screen, the file for the parent volume should open.  You should see blue tick marks on the right to indicate information messages triggered by particular sections of the XML. 

(Please note: Upon human review, not all messages will be actionable. For that reason, the alerts are categorized as information messages and not warnings.)

![](https://user-images.githubusercontent.com/8484286/38892108-4f5b04f8-4254-11e8-941e-af84bc14846a.png)


Now, you are ready to perform secondary review of dates within your chosen set of FRUS volumes.