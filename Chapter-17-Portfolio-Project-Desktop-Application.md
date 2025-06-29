# Chapter 17: Portfolio Project – Building a Professional Desktop Application

## Overview

In this final portfolio chapter, we'll build TaskMaster Pro, a sophisticated desktop application that showcases Sona's capabilities for creating modern, user-friendly desktop software. This project will demonstrate professional GUI development, advanced user experience design, application architecture, and distribution strategies.

## Learning Objectives

-   Design and implement a modern desktop application with professional UX
-   Master advanced GUI programming techniques in Sona
-   Implement application state management and data persistence
-   Apply design patterns for desktop application architecture
-   Learn application packaging and distribution strategies
-   Create accessible and inclusive user interfaces

## Project: TaskMaster Pro - Professional Task Management Desktop Application

### Section 1: Application Architecture and Design

```sona
# TaskMasterPro.sona
# A professional desktop task management application

import GUI from 'sona.desktop'
import Database from 'sona.data'
import Notifications from 'sona.system'
import Settings from 'sona.config'

class TaskMasterPro:
    constructor():
        self.database = Database.SQLite.new("taskmaster.db")
        self.settings = Settings.load("config.json")
        self.notificationManager = Notifications.new()
        self.mainWindow = null
        self.currentUser = null

        # Initialize application
        self.initializeDatabase()
        self.setupApplicationTheme()

    def initializeDatabase():
        # Create database schema if it doesn't exist
        self.database.execute("""
            CREATE TABLE IF NOT EXISTS tasks (
                id INTEGER PRIMARY KEY,
                title TEXT NOT NULL,
                description TEXT,
                priority INTEGER DEFAULT 1,
                status TEXT DEFAULT 'pending',
                created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
                due_date DATETIME,
                completed_at DATETIME,
                category_id INTEGER,
                FOREIGN KEY (category_id) REFERENCES categories(id)
            )
        """)

        self.database.execute("""
            CREATE TABLE IF NOT EXISTS categories (
                id INTEGER PRIMARY KEY,
                name TEXT UNIQUE NOT NULL,
                color TEXT DEFAULT '#3498db',
                icon TEXT DEFAULT 'folder'
            )
        """)

    def setupApplicationTheme():
        # Load and apply application theme
        theme = self.settings.get('theme', 'modern-light')
        GUI.Theme.apply(theme)
```

### Section 2: Modern User Interface Implementation

```sona
# MainWindow.sona
class MainWindow:
    constructor(app: TaskMasterPro):
        self.app = app
        self.window = GUI.Window.new()
            .withTitle("TaskMaster Pro")
            .withSize(1200, 800)
            .withMinSize(800, 600)
            .withIcon("assets/taskmaster-icon.png")

        self.setupMenuBar()
        self.setupToolbar()
        self.setupMainLayout()
        self.setupStatusBar()
        self.setupKeyboardShortcuts()

    def setupMenuBar():
        menuBar = GUI.MenuBar.new()

        # File Menu
        fileMenu = menuBar.addMenu("File")
        fileMenu.addAction("New Task", shortcut: "Ctrl+N", callback: self.createNewTask)
        fileMenu.addAction("Import Tasks", callback: self.importTasks)
        fileMenu.addAction("Export Tasks", callback: self.exportTasks)
        fileMenu.addSeparator()
        fileMenu.addAction("Settings", shortcut: "Ctrl+,", callback: self.openSettings)
        fileMenu.addAction("Exit", shortcut: "Ctrl+Q", callback: self.close)

        # Edit Menu
        editMenu = menuBar.addMenu("Edit")
        editMenu.addAction("Undo", shortcut: "Ctrl+Z", callback: self.undo)
        editMenu.addAction("Redo", shortcut: "Ctrl+Y", callback: self.redo)
        editMenu.addSeparator()
        editMenu.addAction("Find", shortcut: "Ctrl+F", callback: self.showSearchBar)

        # View Menu
        viewMenu = menuBar.addMenu("View")
        viewMenu.addAction("Toggle Sidebar", shortcut: "Ctrl+B", callback: self.toggleSidebar)
        viewMenu.addAction("Full Screen", shortcut: "F11", callback: self.toggleFullScreen)

        self.window.setMenuBar(menuBar)

    def setupMainLayout():
        # Create main layout with sidebar and content area
        mainLayout = GUI.HorizontalLayout.new()

        # Sidebar for categories and filters
        self.sidebar = self.createSidebar()
        mainLayout.addWidget(self.sidebar, stretch: 0)

        # Main content area
        contentArea = GUI.VerticalLayout.new()

        # Task list view
        self.taskListView = self.createTaskListView()
        contentArea.addWidget(self.taskListView, stretch: 1)

        # Task details panel
        self.taskDetailsPanel = self.createTaskDetailsPanel()
        contentArea.addWidget(self.taskDetailsPanel, stretch: 0)

        mainLayout.addWidget(contentArea, stretch: 1)
        self.window.setCentralWidget(mainLayout)
```

### Section 3: Advanced Task Management Components

```sona
# TaskComponents.sona
class TaskListView:
    constructor():
        self.listWidget = GUI.ListView.new()
        self.setupColumns()
        self.setupSorting()
        self.setupFiltering()
        self.setupContextMenu()

    def setupColumns():
        self.listWidget.addColumn("Task", width: 300)
        self.listWidget.addColumn("Priority", width: 80)
        self.listWidget.addColumn("Status", width: 100)
        self.listWidget.addColumn("Due Date", width: 120)
        self.listWidget.addColumn("Category", width: 100)

    def setupContextMenu():
        contextMenu = GUI.ContextMenu.new()
        contextMenu.addAction("Edit Task", callback: self.editSelectedTask)
        contextMenu.addAction("Mark Complete", callback: self.markTaskComplete)
        contextMenu.addAction("Duplicate Task", callback: self.duplicateTask)
        contextMenu.addSeparator()
        contextMenu.addAction("Delete Task", callback: self.deleteTask)

        self.listWidget.setContextMenu(contextMenu)

class TaskDetailsPanel:
    constructor():
        self.panel = GUI.Panel.new()
        self.currentTask = null
        self.setupForm()

    def setupForm():
        layout = GUI.FormLayout.new()

        # Task title
        self.titleEdit = GUI.LineEdit.new()
            .withPlaceholder("Enter task title...")
            .withValidator(GUI.Validators.NotEmpty)
        layout.addRow("Title:", self.titleEdit)

        # Description
        self.descriptionEdit = GUI.TextEdit.new()
            .withPlaceholder("Enter task description...")
            .withHeight(100)
        layout.addRow("Description:", self.descriptionEdit)

        # Priority selection
        self.priorityCombo = GUI.ComboBox.new()
            .addItems(["Low", "Medium", "High", "Critical"])
        layout.addRow("Priority:", self.priorityCombo)

        # Due date
        self.dueDateEdit = GUI.DateTimeEdit.new()
            .withCalendarPopup(true)
        layout.addRow("Due Date:", self.dueDateEdit)

        # Category selection
        self.categoryCombo = GUI.ComboBox.new()
        self.loadCategories()
        layout.addRow("Category:", self.categoryCombo)

        # Action buttons
        buttonLayout = GUI.HorizontalLayout.new()
        self.saveButton = GUI.Button.new("Save")
            .withStyle("primary")
            .withCallback(self.saveTask)
        self.cancelButton = GUI.Button.new("Cancel")
            .withCallback(self.cancelEdit)

        buttonLayout.addWidget(self.saveButton)
        buttonLayout.addWidget(self.cancelButton)
        layout.addRow("", buttonLayout)

        self.panel.setLayout(layout)
```

### Section 4: Application State Management

```sona
# StateManager.sona
class ApplicationState:
    constructor():
        self.tasks = []
        self.categories = []
        self.filters = FilterState.new()
        self.selection = SelectionState.new()
        self.observers = []

    def addTask(task: Task):
        self.tasks.append(task)
        self.notifyObservers('task_added', task)

    def updateTask(taskId: int, updates: Dictionary):
        task = self.findTaskById(taskId)
        if task:
            task.update(updates)
            self.notifyObservers('task_updated', task)

    def deleteTask(taskId: int):
        task = self.findTaskById(taskId)
        if task:
            self.tasks.remove(task)
            self.notifyObservers('task_deleted', task)

    def addObserver(observer: StateObserver):
        self.observers.append(observer)

    def notifyObservers(event: string, data: any):
        for observer in self.observers:
            observer.onStateChanged(event, data)

class Task:
    constructor(title: string, description: string = ""):
        self.id = generateUUID()
        self.title = title
        self.description = description
        self.priority = Priority.MEDIUM
        self.status = TaskStatus.PENDING
        self.createdAt = DateTime.now()
        self.dueDate = null
        self.completedAt = null
        self.categoryId = null

    def markComplete():
        self.status = TaskStatus.COMPLETED
        self.completedAt = DateTime.now()

    def setDueDate(date: DateTime):
        self.dueDate = date

    def setPriority(priority: Priority):
        self.priority = priority
```

### Section 5: Data Persistence and Settings

```sona
# DataPersistence.sona
class TaskRepository:
    constructor(database: Database):
        self.db = database

    def saveTasks(tasks: Array[Task]) -> bool:
        try:
            self.db.beginTransaction()

            for task in tasks:
                if task.isNew():
                    self.insertTask(task)
                else:
                    self.updateTask(task)

            self.db.commitTransaction()
            return true
        catch error:
            self.db.rollbackTransaction()
            return false

    def loadTasks() -> Array[Task]:
        query = """
            SELECT t.*, c.name as category_name, c.color as category_color
            FROM tasks t
            LEFT JOIN categories c ON t.category_id = c.id
            ORDER BY t.created_at DESC
        """

        results = self.db.query(query)
        return results.map(row => Task.fromDatabaseRow(row))

    def searchTasks(searchTerm: string) -> Array[Task]:
        query = """
            SELECT * FROM tasks
            WHERE title LIKE ? OR description LIKE ?
            ORDER BY priority DESC, created_at DESC
        """

        searchPattern = f"%{searchTerm}%"
        results = self.db.query(query, [searchPattern, searchPattern])
        return results.map(row => Task.fromDatabaseRow(row))

class SettingsManager:
    constructor():
        self.settingsFile = "config.json"
        self.settings = self.loadSettings()

    def loadSettings() -> Dictionary:
        try:
            return JSON.parseFile(self.settingsFile)
        catch:
            return self.getDefaultSettings()

    def saveSettings():
        JSON.writeFile(self.settingsFile, self.settings)

    def getDefaultSettings() -> Dictionary:
        return {
            'theme': 'modern-light',
            'autoSave': true,
            'notificationsEnabled': true,
            'windowPosition': {'x': 100, 'y': 100},
            'windowSize': {'width': 1200, 'height': 800}
        }
```

### Section 6: Notifications and System Integration

```sona
# NotificationSystem.sona
class NotificationManager:
    constructor():
        self.enabled = true
        self.systemNotifications = Notifications.System.new()

    def scheduleTaskReminder(task: Task):
        if task.dueDate and self.enabled:
            reminderTime = task.dueDate.subtract(hours: 1)

            self.systemNotifications.schedule(
                time: reminderTime,
                title: "Task Reminder",
                message: f"Task '{task.title}' is due in 1 hour",
                icon: "assets/reminder-icon.png",
                callback: self.openTaskDetails(task.id)
            )

    def showCompletionNotification(task: Task):
        self.systemNotifications.show(
            title: "Task Completed",
            message: f"Well done! '{task.title}' has been completed.",
            type: NotificationType.SUCCESS,
            duration: 3000
        )
```

## Hands-On Exercises

### Exercise 1: Basic Desktop Application

```sona
# Exercise 1: Create a simple task manager
def createBasicTaskManager():
    app = TaskMasterPro.new()
    window = MainWindow.new(app)

    # Add sample tasks
    sampleTasks = [
        Task.new("Complete project documentation"),
        Task.new("Review code changes"),
        Task.new("Prepare presentation slides")
    ]

    for task in sampleTasks:
        app.state.addTask(task)

    window.show()
    app.run()
```

### Exercise 2: Advanced Features Implementation

```sona
# Exercise 2: Implement advanced features
def implementAdvancedFeatures():
    app = TaskMasterPro.new()

    # Setup notification system
    app.notificationManager.enabled = true

    # Add keyboard shortcuts
    app.addGlobalShortcut("Ctrl+N", app.createQuickTask)
    app.addGlobalShortcut("Ctrl+Shift+T", app.showTaskList)

    # Setup auto-save
    app.enableAutoSave(interval: 30000) # 30 seconds

    # Launch application
    app.launch()
```

## Application Distribution and Packaging

### Section 7: Building and Distribution

```sona
# BuildConfiguration.sona
class ApplicationBuilder:
    constructor():
        self.buildConfig = BuildConfig.new()

    def configureForWindows():
        self.buildConfig
            .setTarget("windows")
            .setArchitecture("x64")
            .setInstallerType("msi")
            .addDependencies(["sona-runtime", "sqlite3"])
            .setIcon("assets/taskmaster.ico")

    def configureForMacOS():
        self.buildConfig
            .setTarget("macos")
            .setArchitecture("universal")
            .setInstallerType("dmg")
            .setBundleId("com.company.taskmaster")
            .setIcon("assets/taskmaster.icns")

    def configureForLinux():
        self.buildConfig
            .setTarget("linux")
            .setArchitecture("x64")
            .setInstallerType("appimage")
            .addDependencies(["sona-runtime", "libsqlite3"])

    def build() -> BuildResult:
        builder = SonaBuilder.new(self.buildConfig)
        return builder.compile()
```

## Accessibility and Inclusive Design

### Section 8: Accessibility Features

```sona
# AccessibilityFeatures.sona
class AccessibilityManager:
    constructor(window: MainWindow):
        self.window = window
        self.setupAccessibilityFeatures()

    def setupAccessibilityFeatures():
        # High contrast mode support
        self.window.addTheme("high-contrast")

        # Keyboard navigation
        self.setupKeyboardNavigation()

        # Screen reader support
        self.setupScreenReaderSupport()

        # Font scaling
        self.setupFontScaling()

    def setupKeyboardNavigation():
        # Tab order for all interactive elements
        self.window.setTabOrder([
            self.window.sidebar,
            self.window.taskListView,
            self.window.taskDetailsPanel
        ])

    def setupScreenReaderSupport():
        # Add ARIA labels and descriptions
        self.window.taskListView.setAccessibleName("Task List")
        self.window.taskDetailsPanel.setAccessibleName("Task Details")
```

## Testing and Quality Assurance

### Section 9: Testing Strategy

```sona
# TestSuite.sona
class TaskMasterProTests:
    def testTaskCreation():
        task = Task.new("Test Task", "Test Description")
        assert task.title == "Test Task"
        assert task.status == TaskStatus.PENDING
        assert task.id != null

    def testTaskCompletion():
        task = Task.new("Complete Me")
        task.markComplete()
        assert task.status == TaskStatus.COMPLETED
        assert task.completedAt != null

    def testDatabaseOperations():
        db = Database.SQLite.memory()
        repo = TaskRepository.new(db)

        task = Task.new("Database Test")
        success = repo.saveTasks([task])
        assert success == true

        loadedTasks = repo.loadTasks()
        assert loadedTasks.length == 1
        assert loadedTasks[0].title == "Database Test"
```

## Executive Function Support Features

-   **Visual Progress Indicators**: Clear progress bars and status indicators
-   **Customizable Reminders**: Flexible notification system with multiple reminder options
-   **Task Breakdown Tools**: Features to break large tasks into smaller, manageable steps
-   **Time Management**: Built-in timer and time tracking capabilities
-   **Organization Tools**: Categories, tags, and filtering options for better task organization

## Performance Optimization

### Section 10: Optimization Techniques

```sona
# PerformanceOptimization.sona
class PerformanceManager:
    def optimizeTaskLoading():
        # Implement lazy loading for large task lists
        # Use virtual scrolling for better performance
        # Cache frequently accessed data

    def optimizeMemoryUsage():
        # Implement object pooling for tasks
        # Use weak references where appropriate
        # Regular garbage collection hints

    def optimizeRendering():
        # Use efficient update strategies
        # Implement dirty region tracking
        # Optimize redraw operations
```

## Deployment and Distribution Strategies

1. **Multi-Platform Support**

    - Windows MSI installer
    - macOS DMG package
    - Linux AppImage distribution

2. **Auto-Update System**

    - Implement secure update mechanism
    - Version checking and notification
    - Rollback capabilities

3. **User Data Migration**
    - Backup and restore functionality
    - Cross-platform data synchronization
    - Import/export capabilities

## Next Steps and Advanced Topics

1. **Cloud Integration**

    - Task synchronization across devices
    - Real-time collaboration features
    - Cloud backup and restore

2. **Mobile Companion App**

    - Cross-platform mobile application
    - Synchronization with desktop version
    - Offline capabilities

3. **Plugin System**
    - Extensible architecture
    - Third-party integrations
    - Custom workflow automation

## Conclusion

This chapter has guided you through building a complete, professional desktop application using Sona. TaskMaster Pro demonstrates advanced GUI programming, application architecture, data persistence, and distribution strategies. The project showcases how Sona can be used to create sophisticated desktop applications that are both powerful and accessible.

The skills developed in this chapter prepare you for professional desktop application development, incorporating modern UX design principles, accessibility standards, and robust software engineering practices. You now have the knowledge to create desktop applications that can compete with commercial software while maintaining high standards of code quality and user experience.

This concludes our comprehensive journey through Sona programming, from basic concepts to advanced professional applications. You're now equipped with the knowledge and skills to tackle real-world programming challenges and build sophisticated software solutions using Sona.
