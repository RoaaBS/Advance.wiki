Welcome to the Advance wiki!

Backend Framework:Node.js
Wiki Documentation: GitHub
API Documentation:Postman, the url(http://localhost:5000/)
-----------------------------------------------------------------------------------------------------------------
CommuniCraft fosters collaborative creativity and connection through shared craft projects. This document outlines the robust backend API that powers the platform, enabling users to manage projects, connect through skills, plan collaboratively, share resources, and showcase their creations.
 	Project Library: A curated collection of craft projects with detailed information and filtering options.
 	Skill Matching: Users create profiles showcasing their skills and interests, facilitating connections with potential collaborators.
 	Collaborative Planning: Teams coordinate through integrated communication tools, plan tasks within projects, and manage team members with different roles and permissions.
 	Resource Sharing: Users can list available resources, promoting resourcefulness and reducing individual costs.
 	Showcase and Sharing: Users can share completed projects, fostering community engagement and inspiring others.
----------------------------------------------------------------------------------------------------------------------------
The system:
First : The user
  Data Model:
        email
        username
        password
        location
        photo
    API Endpoints:
        POST api/users: create user(Register)   
        POST api/auth/login: Login
        PUT  api/users/:ID : update user data
        PUT  api/users/:id : upload user photo(profile picture),default photo is:"default.jpg"
        GET  api/users : Get all user
        GET  api/users/:id : Get user by id
        DELETE  api/users/:id : Delete the user    
           
Core Features:
1. Project Library:
•	Data Model:
•	Project ID (unique identifier)
•	project type
•	Title
•	Description
•	Difficulty level (beginner, intermediate, advanced)
•	Estimated time to complete
•	Skills required (list of skills)
•	Materials needed (list of materials)
•	Group size (individual, small group, large group)
•	Images (optional)
•	API Endpoints:
•	GET /api/projects: Retrieve all projects.
•	GET /api/projects/{id}: Retrieve a specific project by ID.
•	POST /api/projects: Create a new project (admin or authenticated user required).
•	PUT /api/projects/:id: Update an existing project (admin or project owner required).
•	DELETE /api/projects/:id: Delete a project (admin or project owner required).
2. Skill Matching:
•	Data Model:
•	User ID (unique identifier)
•	Name
•	Profile picture (optional)
•	Skills (list of skills with proficiency levels)
•	Interests (list of craft categories or project types)
•	API Endpoints:
        Post /api/projects:  creat new project 
        GET /api/:userId:  Get users skill
•	GET /api/skill/:skill/i: Get All users with a certain interests
•	GET /api/skill/:skill/s: Get All users with a certain skill
•	PUT /api/skillid: Update user profile.
•	DELETE /api/skillid: delete user skill

3. Collaborative Planning:
•	Data Model:
•	Project ID (foreign key referencing Project)
•	Team member ID (foreign key referencing User)
•	Role (admin, collaborator)
•	Permissions (e.g., view, edit, add tasks)
•	API Endpoints:
•	GET /api/Collaborative/:id: Retrieve project name +team members for a specific project.
•	POST /api/Collaborative/:id: Add a team member to a project (project admin required).
•	PUT /api/Collaborative/:id: Update a team member's role or permissions (project admin required).
•	DELETE /api/projects/:id/team/:memberId: Delete - remove a team member from the project (only admin)
4. Resource Sharing:
•	Data Model:
•	User ID (foreign key referencing User)
•	Item name
•	Description
•	Category (material, tool)
•	Location (optional)
•	Availability (available, unavailable)
•	API Endpoints:
•	GET /api/resourceSharing: Retrieve all available resources.
•	GET /api/resourceSharing/:id: Retrieve resources offered by a specific user.
•	POST /api/resourceSharings: Add a resource.
•	PUT /api/resourceSharing/:id: Update resource details.
•	DELETE /api/resourceSharing/:id: Delete a resource.
5. Showcase and Sharing:
•	Data Model:
•	Project ID (foreign key referencing Project)
•	project owner ID (foreign key referencing User who created the showcase)
•	Title
•	Description
•	Team

•	API Endpoints:
•	POST /api/showcases: Create a showcase for a project (project team member required).
•	PUT /api/showcases/:showcaseId: Update a showcase (authenticated user and showcase creator required).
•	DELETE /api/showcases/:showcaseId: Delete a showcase (authenticated user and showcase creator


** External API: the api sent the city then get the tempurture,GET api/weather/:city 
**send email to user with weather data for the city API: Get api/mail/:city/:email : Route to fetch weather data and send email
also when user signup successfully: send email with this msg"Welcome to our platform! Your account has been successfully created." + the weather in our city.
 
