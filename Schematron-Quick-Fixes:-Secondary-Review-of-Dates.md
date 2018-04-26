# Preparation

## Updating Local Software

To work with the secondary dates review quick fixes, first verify your software and HSG project settings are up-to-date.

1. In **oXygenXML**, use the External Tools dropdown menu (i.e., the green triangle icon on the toolbar) to select `Generate troubleshooting report` [Also available via the oXygen menu bar: `Tools` > `External Tools` > `Generate troubleshooting report`]

  - In the report, find "Versions of installed apps" near the end of the build report.  Compare your local versions to the most current version of GitHub Desktop and oXygenXML.
    - As of April 17, 2018, the current software versions are:
      - GitHub Desktop v1.1.1
      - oXygen XML Editor v20.0
  - To upgrade, follow the steps listed here: https://github.com/HistoryAtState/hsg-project/wiki/setup#updating-from-an-old-setup


2. In **GitHub**, navigate to `hsg-project` as current repository and fetch any updates from origin.

![](https://user-images.githubusercontent.com/8484286/38890936-e24f0d30-4250-11e8-9b47-85c4cb9c124b.png)

3. If you had oXygenXML open, please quit the program and then restart it to make sure any project changes took.


---

## Configuring Validation Scenarios

To work with the secondary dates review quick fixes, first verify your validation scenario is properly configured to accept both the frus.sch and dates-secondary-review.sch files.

1. In oXygenXML, move to the lefthand project pane, right click on `hsg-project/repos/frus/volumes"
  - Select `Validate`
  - Select `Configure Validation Scenario(s)...`


![](https://user-images.githubusercontent.com/8484286/38890002-3273687c-424e-11e8-8119-412a9c7e9e88.png)


2. Under `Project`, select `FRUS TEI + Secondary Review of Dates`

![](https://user-images.githubusercontent.com/8484286/38890932-e010766c-4250-11e8-9cff-36911f8f003a.png)


3. Select one, more than one, or all FRUS volumes to validate
  - Right-click and select `Validate` > `Validate with Schema`

![](https://user-images.githubusercontent.com/8484286/38891728-30c330d4-4253-11e8-8eca-2b5db6a32e39.png)

  - Choose `file:/.../repos/frus/schema/dates-only-secondary-review.sch`

![](https://user-images.githubusercontent.com/8484286/38891718-2b311c8a-4253-11e8-8df6-80322061bdbb.png)


4. When you click on an error message in the batch validation screen, the file for the parent volume should open.  You should see blue tick marks on the right to indicate information messages triggered by particular sections of the XML. 

(Please note: Upon human review, not all messages will be actionable. For this reason, the alerts are categorized as informational messages and not warnings.)

![](https://user-images.githubusercontent.com/8484286/38892108-4f5b04f8-4254-11e8-941e-af84bc14846a.png)


Now, you are ready to perform secondary review of dates within your chosen set of FRUS volumes.