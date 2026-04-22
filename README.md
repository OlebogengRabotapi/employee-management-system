# Employee Management System

A Java Swing-based application for managing employee profiles, job assignments, and payroll in an organization.

## Features

- **User Authentication**: Login system with role-based access
- **Employee Profile Management**: Create and manage employee records
- **Job Assignment**: Assign tasks and roles to employees
- **Payroll Management**: Handle employee compensation
- **Multi-role Support**: Administrator, Technician, and HR roles

## Technologies Used

- **Java**: Core programming language
- **Swing**: GUI framework for desktop application
- **NetBeans**: IDE for development
- **Ant**: Build system

## Project Structure

```
src/
├── ICTElectivesProgrammingProject/
│   └── AdminForm.java          # Administrator interface
└── ictelectives/
    └── programmingproject/
        └── App.java            # Main login application
```

## Getting Started

### Prerequisites

- Java 17 or higher
- NetBeans IDE (recommended) or any Java IDE
- Git (for version control)

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/olebogeng-rabotapi/employee-management-system.git
   cd employee-management-system
   ```

2. **Open in NetBeans:**
   - Launch NetBeans IDE
   - File → Open Project
   - Select the cloned directory

### Running the Application

1. **Using NetBeans:**
   - Open the project in NetBeans
   - Right-click on the project and select "Run"

2. **Using Command Line:**
   ```bash
   # Compile the project
   ant compile

   # Run the application
   ant run
   ```

3. **Manual Execution:**
   ```bash
   # Compile
   javac -cp src -d build/classes src/ictelectives/programmingproject/*.java src/ICTElectivesProgrammingProject/*.java

   # Run
   java -cp build/classes ictelectives.programmingproject.App
   ```

## Usage

1. **Login**: Use the following credentials to log in:
   - Username: `admin`
   - Password: `admin123`

2. **Administrator Panel**:
   - Create new employee profiles
   - Assign jobs to employees
   - Manage payroll
   - Access various administrative functions

## Development

### Building from Source

```bash
# Clean previous build
ant clean

# Compile
ant compile

# Create JAR
ant jar

# Run tests
ant test
```

### Project Structure

```
employee-management-system/
├── src/
│   ├── ICTElectivesProgrammingProject/
│   │   └── AdminForm.java          # Administrator interface
│   └── ictelectives/
│       └── programmingproject/
│           └── App.java            # Main login application
├── build/
│   └── classes/                    # Compiled classes
├── nbproject/                      # NetBeans project files
├── build.xml                       # Ant build configuration
├── manifest.mf                     # JAR manifest
├── README.md                       # This file
├── LICENSE                         # MIT License
├── .gitignore                      # Git ignore rules
└── .gitattributes                  # Git attributes
```

### Adding New Features

1. Create new Swing forms in NetBeans
2. Add action listeners for button functionality
3. Implement business logic in the respective methods
4. Update the main application flow as needed

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Future Enhancements

- Database integration for persistent storage
- User registration system
- Advanced payroll calculations
- Reporting and analytics
- Multi-user concurrent access
- Data export/import functionality

## GitHub Setup

To upload this project to GitHub:

1. **Create a GitHub repository:**
   - Go to https://github.com and sign in
   - Click "New repository"
   - Name it `employee-management-system` or your preferred name
   - Don't initialize with README (we already have one)

2. **Initialize Git and push:**
   ```bash
   # Initialize Git repository
   git init

   # Add all files
   git add .

   # Commit the files
   git commit -m "Initial commit: Employee Management System"

  
   # Push to GitHub
   git push -u origin master
   ```

3. **For subsequent commits:**
   ```bash
   git add .
   git commit -m "Your commit message"
   git push
   ```

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

Developed as part of ICT Electives & Programming Project coursework.