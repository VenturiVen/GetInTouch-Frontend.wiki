## Frontend Dev Environment Setup
### Pre-Requisites
- Clone Frontend repository

### Run Frontend Development Environment
1. Change terminal directory to /GetInTouch-Frontend (e.g., run: cd GetInTouch-Frontend)
2. Create a .env file with a constant called 'VITE_BACKEND_URL' and set it to the backend's url (e.g., 'VITE_BACKEND_URL=http://localhost:8080')
3. Run 'npm install'
5. Run 'npm run dev'

## Project Structure
This project follows the structure of a layered architecture. Directories with a layer name contains code that performs actions following the purpose of the layer.
```
/src
    # layers
    /ui             # ui layer: aka presentation or API layer, contains React components
    /service        # service layer: aka business layer, react hooks and service logic
    /repo           # repository layer: data abstraction (logic to get data, will call database layer)
    /infra          # infrastructure layer: API calls

    # application
    /app            # app setup
    /assets         # misc static files (e.g., images, branding, fonts)
    /styles         # styles that are applied globally, can be called globally
    main.jsx        # entry point
```

