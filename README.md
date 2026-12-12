# Disclosure of AI usage
To develop this project, Claude CLI (Anthropic) was used to debug, suggest, and design the project. All AI output was reviewed by the team and all application code was tested by the team before making changes.

# Item Inventory Management System
This is a Capstone 1 project repository.

A React + Vite app for tracking IT equipment inventory (add/edit/delete items, search, status stats). Equipment data is stored in PostgreSQL. Only admin users have the privilige to change what is in the inventory (add/edit/delete items, search, status). Non-admin users are only granted to search equipments and see the current status of the available equipments. 

# What do you need to run the project
To run the project, you need a sample database(Supabase preferred) to experience the full demo. 
.env file contains the following:

VITE_PUBSLISHABLE_KEY = your_key
VITE_PROJECT_LINK = your_link

## Development

```
npm install
npm run dev

Note: Peer Dependency issue might occur: Run npm install --force that case. 
```

## Build

```
npm run build
```

