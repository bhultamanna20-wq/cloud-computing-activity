# CareerCraft Studio

Create a complete, modern, professional AI Resume Builder web application called “CareerCraft”.

The website should be fully responsive and work perfectly on desktop, tablet, and mobile.

1. Technology

Use:

React + TypeScript

Tailwind CSS

Supabase for authentication and database

Modern component-based architecture

Clean and reusable components

Responsive design

2. Landing Page

Create an attractive landing page with:

Navbar with logo “CareerCraft”

Home

Features

Templates

How It Works

Login

Sign Up

“Build My Resume” CTA button

Hero section:

Heading:
“Build a Professional Resume with AI”

Subheading:
“Create an impressive, job-ready resume in minutes with AI-powered content suggestions and professional templates.”

Buttons:

“Create My Resume”

“Explore Templates”

Add a professional resume illustration/mockup.

Create a Features section with cards:

AI-Powered Resume Writing

Professional Templates

Live Resume Preview

ATS-Friendly Resumes

Easy PDF Download

Save & Edit Resumes

Create a “How It Works” section:

Enter Your Information

Let AI Improve Your Content

Choose a Professional Template

Download Your Resume

Create a Templates preview section showing different resume designs.

Create a final CTA section:

“Ready to create your professional resume?”

Button: “Start Building Now”

Add a professional footer.

3. Authentication

Implement Supabase authentication.

Create:

Sign Up page

Fields:

Full Name

Email

Password

Confirm Password

Buttons:

Create Account

Continue with Google (UI can be prepared if OAuth is not configured)

Login page

Fields:

Email

Password

Remember me

Forgot Password

After successful login, redirect the user to the Dashboard.

Protect dashboard and resume-builder routes so unauthenticated users cannot access them.

4. Dashboard

Create a modern dashboard after login.

Sidebar:

Dashboard

My Resumes

Create Resume

Templates

Profile

Settings

Logout

Dashboard content:

Welcome message:
“Welcome back! Ready to build your next opportunity?”

Show:

Total Resumes

Last Edited Resume

Resume Completion Percentage

Add “Create New Resume” button.

Display “My Resumes” as cards with:

Resume name

Template preview

Last updated

Edit button

Duplicate button

Download PDF button

Delete button

5. Resume Builder

Create a multi-step resume builder.

Show a progress indicator at the top.

Steps:

Step 1: Personal Information

Fields:

Full Name

Professional Title

Email

Phone

Location

LinkedIn

GitHub

Portfolio

Profile Photo (optional)

Step 2: Professional Summary

Fields:

Professional Summary

Add an “Improve with AI” button.

AI should generate/improve the summary based on the user's information.

Step 3: Education

Allow users to add multiple education entries.

Fields:

Degree

College/University

Location

Start Date

End Date

Description

Buttons:

Add Education

Edit

Delete

Step 4: Work Experience

Allow multiple experiences.

Fields:

Job Title

Company

Location

Start Date

End Date

Currently Working checkbox

Job Description

Add:
“Improve with AI”

AI should convert basic job descriptions into professional resume bullet points.

Step 5: Skills

Allow users to add skills.

Examples:

Java

Python

React

SQL

HTML

CSS

JavaScript

Include skill proficiency indicators if appropriate.

Step 6: Projects

Fields:

Project Name

Description

Technologies Used

Project Link

GitHub Link

Add an “Improve with AI” button.

Step 7: Certifications

Fields:

Certification Name

Issuing Organization

Issue Date

Credential URL

Step 8: Achievements

Allow users to add achievements, awards, competitions, etc.

Step 9: Additional Information

Include:

Languages

Hobbies

Interests

Volunteer Experience

References

6. Live Resume Preview

The resume builder should have a live preview panel.

Desktop layout:

LEFT SIDE:
Resume editing form

RIGHT SIDE:
Live resume preview

Whenever the user changes information, the preview should update immediately.

Add controls:

Zoom In

Zoom Out

Full Screen Preview

7. Resume Templates

Create at least 5 professional templates:

Modern

Professional

Minimal

Creative

Executive

Each template should have a different professional layout.

Users should be able to select a template and immediately see their information in that template.

Add:
“Use This Template”

8. AI Features

Create an AI assistant inside the resume builder.

Add buttons such as:

Improve Summary

Improve Job Description

Generate Professional Summary

Generate Project Description

Generate Skills Suggestions

Fix Grammar

Make More Professional

Make ATS-Friendly

Create an AI assistant panel where users can enter instructions such as:

“Make this summary more professional.”

The AI response should be shown to the user with:

Use This

Regenerate

Copy

Do not expose API keys in frontend code.

Use a secure backend/server-side function for AI API calls.

Prepare the application so an AI API such as Google Gemini can be connected securely through environment variables.

9. ATS Resume Checker

Add an ATS Score feature.

Display:

ATS Score: 85/100

Show categories:

Keywords

Formatting

Skills

Experience

Education

Contact Information

Provide suggestions such as:

“Add more keywords related to your target job.”

Include a “Check ATS Score” button.

10. Job Description Matching

Add an optional section where the user can paste a job description.

Button:
“Analyze My Resume”

Compare the resume with the job description and show:

Match percentage

Missing keywords

Recommended skills

Improvement suggestions

11. PDF Download

Add a prominent:

Download Resume PDF

button.

The generated PDF should:

Preserve the selected template

Have professional formatting

Be A4 size

Not cut text between pages

Have proper margins

Be print-friendly

Also provide:

Print Resume

Preview Resume

12. Database

Use Supabase database.

Create tables for:

profiles

id

full_name

email

created_at

resumes

id

user_id

resume_name

template

resume_data

created_at

updated_at

Store all resume sections in a structured JSON format or suitable relational structure.

Users must only be able to access their own resumes.

Implement proper Supabase Row Level Security (RLS).

13. Profile Page

Allow users to:

Edit name

Edit email

Upload profile photo

Change password

Delete account

14. Settings

Create settings for:

Account

Notifications

Theme

Privacy

Include Dark Mode / Light Mode.

15. UI/UX

Design should look like a real premium SaaS application.

Style:

Clean

Modern

Professional

Minimal

Attractive

Easy to use

Use:

Rounded cards

Subtle shadows

Smooth transitions

Modern typography

Clear buttons

Proper spacing

Professional icons

Use a professional blue/purple accent color scheme.

Make sure the interface is not overcrowded.

16. Important Functionality

The application must actually work.

Implement:

Authentication

Protected routes

Create resume

Edit resume

Save resume

Auto-save where possible

Delete resume

Duplicate resume

Template switching

Live preview

AI improvement buttons

ATS checking

PDF generation

Responsive design

Logout

Do not create only static UI mockups.

All buttons should have meaningful functionality.

17. Error Handling

Add proper:

Loading states

Empty states

Success messages

Error messages

Form validation

Confirmation dialogs before deleting resumes

If Supabase or AI configuration is missing, show a clear user-friendly message instead of crashing.

18. Final Navigation

Routes should include:

/
/login
/signup
/dashboard
/resumes
/resume/new
/resume/:id/edit
/templates
/profile
/settings

Make the entire application polished and production-ready.

Before finishing, test the main user flow:

Sign Up → Login → Dashboard → Create Resume → Enter Information → AI Improve → Select Template → Live Preview → Save → Download PDF.

The final result should look like a professional commercial AI Resume Builder rather than a basic college project.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/0bd31b5f-b7b1-4bcd-bc31-8d198f39f500).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
