# EduCoach

EduCoach is a Power Platform solution that combines a Copilot-powered bot and SharePoint knowledge sources to support academic advising and course guidance.

## What this project includes

- A Power Apps / Copilot solution under `Project/`
- A SharePoint-backed course catalog integration
- A sample student handbook Markdown file in `assets/student-handbook.md`
- A sample course list CSV in `assets/sample-course-catalog.csv`

## Required SharePoint setup

1. Create a new SharePoint site.
   - Recommended type: Communication site or Team site.
   - Example site URL: `https://<tenant>.sharepoint.com/sites/EduCoach`

2. Upload the student handbook Markdown file to the site default document library.
   - Use `student-handbook.md`
   - Place it in the library root.
   - The bot expects the Student Handbook content to be available from the SharePoint site.

3. Create a SharePoint list named `Courses`.
   - Import `assets/sample-course-catalog.csv` into the `Courses` list.
   - Ensure the list contains at least these columns with these field types:
     - `course_code` — Single line of text (course code)
     - `title` — Single line of text (course name)
     - `credits` — Number
     - `prerequisites` — Choice
     - `degree_requirement` — Single line of text
     - `semester_offered` — Choice

4. Verify the SharePoint list and document library are accessible by the Power Platform environment where the solution is deployed.

## Power Platform / Solution installation

1. Open Power Apps or Power Automate and import the solution package from the repo root:
   - `EduCoach_1_0_0_3.zip`
   - Use the import wizard and choose the existing solution or create a new solution as needed.
2. After import, open the imported solution and configure the connection references:
   - `edu_EduCoach.shared_sharepointonline.bf2820bba98147698974601586093f98`
   - `edu_EduCoach.shared_office365.fce6b6a55f7a4d90aa6f42dea20af0ef`
   - `edu_EduCoach.shared_planner.f9d467c88d5046f48118e7a909bc28c9`
   - `edu_EduCoach.shared_microsoftcopilotstudio.4344a52a08774ef380c9a0d313978c2e`

3. Confirm the SharePoint connection reference points to the new site URL and the `Courses` list.
4. If you deploy the workflow trigger, confirm the `dataset` is set to your SharePoint site URL and the list table is set to the `Courses` list.
5. Verify the SharePoint student handbook file and `Courses` list are accessible from the imported solution.

## Key resources in this repo

- `assets/student-handbook.md` — Student handbook content to host in SharePoint.
- `assets/sample-course-catalog.csv` — Course catalog data to import into the SharePoint `Courses` list.
- `Project/Assets/botcomponent_connectionreferenceset.xml` — connection mappings for the solution.
- `Project/Workflows/NewcourseaddedinCourses-7A6992CE-3D5E-F111-A826-7C1E523D94DE.json` — automated trigger when a new course is added.

## Notes

- The bot uses SharePoint search sources configured for the `Courses` list and the SharePoint site.
- Keep the SharePoint site permissions aligned so the bot and flow connections can read the `Courses` list and document library.
- If you rename the list or site, update the workflow and topic connection definitions accordingly.
