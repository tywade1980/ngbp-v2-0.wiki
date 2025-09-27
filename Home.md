[NGBP_v2.0_Wiki.md](https://github.com/user-attachments/files/22570562/NGBP_v2.0_Wiki.md)
# 🏗️ NGBP v2.0 - Complete Enterprise Construction Management System Wiki

## 📋 Table of Contents
1. [System Overview](#system-overview)
2. [Departmental AI Orchestrators](#departmental-ai-orchestrators)
3. [Smart System Integration](#smart-system-integration)
4. [Pre-loaded Construction Data](#pre-loaded-construction-data)
5. [Project Lifecycle Templates](#project-lifecycle-templates)
6. [Code Architecture](#code-architecture)
7. [Advanced Features](#advanced-features)
8. [Enterprise Capabilities](#enterprise-capabilities)
9. [User Experience Design](#user-experience-design)
10. [Technical Implementation](#technical-implementation)
11. [API Documentation](#api-documentation)
12. [Deployment Guide](#deployment-guide)

---

## 🎯 System Overview

NGBP v2.0 is a comprehensive, AI-powered construction management system designed to eliminate all common pain points in construction project management. Every feature is designed with one goal: **moving construction projects from initial lead to successful completion**.

### Core Philosophy
```
Lead Capture → Project Creation → Execution → Quality Control → Completion → Payment
```

Every code path, feature, and integration serves this core workflow, ensuring maximum efficiency and profitability for construction companies of all sizes (1-100+ employees).

### Key Differentiators
- **Zero Navigation Friction** - Maximum 2-3 taps to any feature
- **Voice-First Interface** - Complete hands-free operation for field teams
- **Smart System Integration** - Native Android features seamlessly integrated
- **Pre-loaded 2025 Data** - Current labor rates, material costs, and templates
- **Autonomous Workflow** - AI manages dependencies and optimization

---

## 🧠 Departmental AI Orchestrators

### Architecture Overview
Each orchestrator specializes in a specific department while sharing unified context and memory across all systems.

```kotlin
// Base Orchestrator Interface
abstract class BaseOrchestrator {
    abstract val orchestratorName: String
    abstract val capabilities: List<OrchestratorCapability>
    abstract val isActive: StateFlow<Boolean>
    
    abstract suspend fun initialize(): Result<Unit>
    abstract suspend fun processRequest(request: OrchestratorRequest): OrchestratorResponse
    abstract suspend fun shareContext(context: SharedContext)
    abstract suspend fun receiveContext(): Flow<SharedContext>
}

data class SharedContext(
    val projectId: String? = null,
    val clientId: String? = null,
    val currentPhase: String? = null,
    val activeTask: String? = null,
    val userPreferences: Map<String, Any> = emptyMap(),
    val recentActions: List<String> = emptyList(),
    val contextData: Map<String, Any> = emptyMap()
)
```

### 1. Personal Assistant Orchestrator

**Primary Function**: Voice interface and hands-free operation for field teams

**Key Capabilities**:
- Natural language voice commands
- Context-aware responses
- Cross-orchestrator coordination
- Smart notifications

**Code Example**:
```kotlin
@Singleton
class PersonalAssistantOrchestrator @Inject constructor(
    private val voiceService: VoiceService,
    private val notificationService: NotificationService
) : BaseOrchestrator() {
    
    override val orchestratorName = "Personal Assistant"
    
    suspend fun processVoiceCommand(command: String): OrchestratorResponse {
        val processedCommand = analyzeVoiceCommand(command)
        
        return when (processedCommand.intent) {
            "create_project" -> delegateToProjectManager(processedCommand)
            "find_contact" -> searchContacts(processedCommand)
            "get_status" -> getProjectStatus(processedCommand)
            "schedule_task" -> scheduleTask(processedCommand)
            else -> handleGeneralCommand(processedCommand)
        }
    }
    
    private fun analyzeVoiceCommand(command: String): ProcessedCommand {
        return when {
            command.contains("create project", ignoreCase = true) -> 
                ProcessedCommand("create_project", extractProjectEntities(command), 0.9f)
            command.contains("find") && command.contains("contact", ignoreCase = true) -> 
                ProcessedCommand("find_contact", extractContactEntities(command), 0.85f)
            command.contains("status", ignoreCase = true) -> 
                ProcessedCommand("get_status", extractStatusEntities(command), 0.8f)
            else -> ProcessedCommand("general", emptyMap(), 0.5f)
        }
    }
}
```

**Voice Commands Examples**:
- "Create project for kitchen remodel at 123 Main Street"
- "Find contact John from recent calls"
- "What's the status of Project Alpha?"
- "Clock in to framing phase, Project Beta"
- "Take photo of completed foundation work"
- "Schedule concrete delivery for Tuesday morning"

### 2. CRM Orchestrator

**Primary Function**: Lead capture, client management, and smart data extraction

**Key Capabilities**:
- Smart contact creation from calls/SMS
- Address extraction from text messages
- Lead scoring and nurturing
- Communication workflow automation

**Code Example**:
```kotlin
@Singleton
class CRMOrchestrator @Inject constructor(
    private val contactRepository: ContactRepository,
    private val callLogService: CallLogService,
    private val smsService: SMSService
) : BaseOrchestrator() {
    
    suspend fun createLeadFromRecentCall(phoneNumber: String): Lead {
        val recentCall = callLogService.getCallByNumber(phoneNumber)
        val extractedInfo = extractContactInfo(recentCall)
        
        // Check for recent SMS from this number for additional context
        val recentMessages = smsService.getMessagesByNumber(phoneNumber)
        val extractedAddress = recentMessages.mapNotNull { 
            extractAddressFromText(it.body) 
        }.firstOrNull()
        
        return Lead(
            name = extractedInfo.name ?: "Unknown Contact",
            phone = phoneNumber,
            address = extractedAddress ?: "",
            source = "recent_call",
            status = LeadStatus.NEW,
            estimatedValue = 0.0
        )
    }
    
    private fun extractAddressFromText(text: String): String? {
        val addressPatterns = listOf(
            // Street address with city, state, zip
            Regex("""(\d+\s+[A-Za-z\s]+(?:Street|St|Avenue|Ave|Road|Rd|Lane|Ln|Drive|Dr),?\s*[A-Za-z\s]+,?\s*[A-Z]{2}\s*\d{5})"""),
            // Just street address
            Regex("""(\d+\s+[A-Za-z\s]+(?:Street|St|Avenue|Ave|Road|Rd|Lane|Ln|Drive|Dr))""")
        )
        
        for (pattern in addressPatterns) {
            val match = pattern.find(text)
            if (match != null) {
                return match.value.trim()
            }
        }
        return null
    }
}
```

**Smart Data Capture Examples**:
- Recent call from unknown number → "Save as new contact" option
- SMS: "Meet me at 123 Oak Street tomorrow" → Address extraction with "Save to App" option
- Voice: "Add contact Sarah Johnson from yesterday's call"

### 3. Project Management Orchestrator

**Primary Function**: Complete project lifecycle management from inception to completion

**Key Capabilities**:
- Lifecycle-based project templates
- Intelligent task scheduling
- Resource allocation optimization
- Dependency management

**Code Example**:
```kotlin
@Singleton
class ProjectManagementOrchestrator @Inject constructor(
    private val projectRepository: ProjectRepository,
    private val taskRepository: TaskRepository,
    private val templateService: TemplateService
) : BaseOrchestrator() {
    
    suspend fun createProjectFromTemplate(
        projectType: ProjectType,
        squareFootage: Double,
        clientId: String
    ): Project {
        val template = templateService.getTemplate(projectType, squareFootage)
        val tasks = generateTasksFromTemplate(template, squareFootage)
        
        val project = Project(
            name = "${projectType.displayName} - ${getClientName(clientId)}",
            type = projectType,
            clientId = clientId,
            squareFootage = squareFootage,
            estimatedCost = calculateTotalCost(tasks),
            estimatedDuration = calculateTotalDuration(tasks),
            status = ProjectStatus.PLANNING,
            phases = organizePhasesFromTasks(tasks)
        )
        
        val savedProject = projectRepository.insertProject(project)
        taskRepository.insertTasks(tasks.map { it.copy(projectId = savedProject.id) })
        
        return savedProject
    }
    
    private fun generateTasksFromTemplate(
        template: ProjectTemplate, 
        squareFootage: Double
    ): List<Task> {
        val multiplier = calculateMultiplier(squareFootage)
        
        return template.taskTemplates.map { taskTemplate ->
            Task(
                name = taskTemplate.name,
                description = taskTemplate.description,
                category = taskTemplate.category,
                estimatedHours = (taskTemplate.estimatedHours * multiplier).toFloat(),
                laborRate = taskTemplate.laborRate,
                estimatedCost = taskTemplate.estimatedCost * multiplier,
                dependencies = taskTemplate.dependencies,
                phase = taskTemplate.phase,
                status = TaskStatus.NOT_STARTED
            )
        }
    }
}
```

### 4. Analytics Orchestrator

**Primary Function**: Real-time project analytics, cost tracking, and performance optimization

**Key Capabilities**:
- Real-time cost vs budget tracking
- Performance metrics and KPIs
- Predictive analytics
- Executive dashboards

**Code Example**:
```kotlin
@Singleton
class AnalyticsOrchestrator @Inject constructor(
    private val projectRepository: ProjectRepository,
    private val costRepository: CostRepository,
    private val timeRepository: TimeRepository
) : BaseOrchestrator() {
    
    suspend fun generateProjectHealthReport(projectId: String): ProjectHealthReport {
        val project = projectRepository.getProjectById(projectId)
        val costs = costRepository.getCostsByProject(projectId)
        val timeEntries = timeRepository.getTimeEntriesByProject(projectId)
        
        val budgetVariance = calculateBudgetVariance(project, costs)
        val scheduleVariance = calculateScheduleVariance(project, timeEntries)
        val completionPercentage = calculateCompletionPercentage(project)
        val profitMargin = calculateProfitMargin(project, costs)
        
        return ProjectHealthReport(
            projectId = projectId,
            overallHealth = determineOverallHealth(budgetVariance, scheduleVariance),
            budgetVariance = budgetVariance,
            scheduleVariance = scheduleVariance,
            completionPercentage = completionPercentage,
            profitMargin = profitMargin,
            riskFactors = identifyRiskFactors(project, costs, timeEntries),
            recommendations = generateRecommendations(budgetVariance, scheduleVariance)
        )
    }
    
    private fun calculateBudgetVariance(project: Project, costs: List<Cost>): BudgetVariance {
        val totalSpent = costs.sumOf { it.amount }
        val budgetedAmount = project.estimatedCost
        val variance = budgetedAmount - totalSpent
        val variancePercentage = (variance / budgetedAmount) * 100
        
        return BudgetVariance(
            budgeted = budgetedAmount,
            spent = totalSpent,
            remaining = variance,
            variancePercentage = variancePercentage,
            status = when {
                variancePercentage > 10 -> VarianceStatus.UNDER_BUDGET
                variancePercentage < -10 -> VarianceStatus.OVER_BUDGET
                else -> VarianceStatus.ON_BUDGET
            }
        )
    }
}
```

### 5. Design Department Orchestrator

**Primary Function**: 3D modeling, blueprint generation, and technical documentation

**Key Capabilities**:
- AI-assisted blueprint generation
- 3D model creation from 2D plans
- Shop drawing automation
- Material takeoff calculations

**Code Example**:
```kotlin
@Singleton
class DesignOrchestrator @Inject constructor(
    private val modelingService: ModelingService,
    private val blueprintService: BlueprintService,
    private val takeoffService: TakeoffService
) : BaseOrchestrator() {
    
    suspend fun generateBlueprintFromSketch(
        sketchImagePath: String,
        projectType: ProjectType,
        squareFootage: Double
    ): Blueprint {
        // AI-powered sketch analysis
        val sketchAnalysis = analyzeSketch(sketchImagePath)
        
        // Generate base blueprint using AI
        val blueprint = blueprintService.generateFromAnalysis(
            analysis = sketchAnalysis,
            projectType = projectType,
            squareFootage = squareFootage
        )
        
        // Create 3D model from blueprint
        val model3D = modelingService.createModelFromBlueprint(blueprint)
        
        // Generate material takeoffs
        val materialTakeoff = takeoffService.calculateMaterials(blueprint, model3D)
        
        return blueprint.copy(
            model3DId = model3D.id,
            materialTakeoffId = materialTakeoff.id,
            generatedAt = java.util.Date()
        )
    }
    
    suspend fun generateShopDrawings(blueprintId: String): List<ShopDrawing> {
        val blueprint = blueprintService.getBlueprintById(blueprintId)
        val model3D = modelingService.getModelById(blueprint.model3DId)
        
        return listOf(
            generateFoundationDrawing(blueprint, model3D),
            generateFramingDrawing(blueprint, model3D),
            generateElectricalDrawing(blueprint, model3D),
            generatePlumbingDrawing(blueprint, model3D)
        )
    }
}
```

### 6. Marketing Orchestrator

**Primary Function**: Lead generation, proposal automation, and client communication

**Key Capabilities**:
- Automated proposal generation
- Follow-up sequence management
- Client communication workflows
- Lead nurturing campaigns

**Code Example**:
```kotlin
@Singleton
class MarketingOrchestrator @Inject constructor(
    private val proposalService: ProposalService,
    private val communicationService: CommunicationService,
    private val templateService: TemplateService
) : BaseOrchestrator() {
    
    suspend fun generateProposal(
        leadId: String,
        projectType: ProjectType,
        squareFootage: Double
    ): Proposal {
        val lead = leadRepository.getLeadById(leadId)
        val costEstimate = estimateService.generateEstimate(projectType, squareFootage)
        val proposalTemplate = templateService.getProposalTemplate(projectType)
        
        val proposalContent = proposalTemplate.content
            .replace("{CLIENT_NAME}", lead.name)
            .replace("{PROJECT_TYPE}", projectType.displayName)
            .replace("{SQUARE_FOOTAGE}", squareFootage.toString())
            .replace("{ESTIMATED_COST}", String.format("$%.2f", costEstimate.totalCost))
            .replace("{TIMELINE}", costEstimate.estimatedDuration)
        
        val proposal = Proposal(
            leadId = leadId,
            projectType = projectType,
            content = proposalContent,
            estimatedValue = costEstimate.totalCost,
            status = ProposalStatus.DRAFT
        )
        
        return proposalService.saveProposal(proposal)
    }
    
    suspend fun scheduleFollowUpSequence(leadId: String) {
        val followUpSequence = listOf(
            FollowUp(leadId, 1, "Initial thank you and proposal review"),
            FollowUp(leadId, 3, "Follow up on proposal questions"),
            FollowUp(leadId, 7, "Final follow up and next steps"),
            FollowUp(leadId, 14, "Long-term relationship building")
        )
        
        followUpSequence.forEach { followUp ->
            communicationService.scheduleFollowUp(followUp)
        }
    }
}
```

---

## 📱 Smart System Integration

### Native Android Features Integration

#### Call Log Integration
```kotlin
class CallLogService @Inject constructor(
    private val context: Context
) {
    suspend fun getRecentCalls(limit: Int = 10): List<CallInfo> {
        return withContext(Dispatchers.IO) {
            val calls = mutableListOf<CallInfo>()
            val cursor = context.contentResolver.query(
                CallLog.Calls.CONTENT_URI,
                arrayOf(
                    CallLog.Calls.NUMBER,
                    CallLog.Calls.CACHED_NAME,
                    CallLog.Calls.DATE,
                    CallLog.Calls.DURATION,
                    CallLog.Calls.TYPE
                ),
                null,
                null,
                "${CallLog.Calls.DATE} DESC LIMIT $limit"
            )
            
            cursor?.use {
                while (it.moveToNext()) {
                    calls.add(
                        CallInfo(
                            phoneNumber = it.getString(0) ?: "",
                            displayName = it.getString(1),
                            date = Date(it.getLong(2)),
                            duration = it.getInt(3),
                            callType = it.getInt(4)
                        )
                    )
                }
            }
            calls
        }
    }
}

// Usage in contact creation
@Composable
fun ContactCreationScreen() {
    var recentCalls by remember { mutableStateOf<List<CallInfo>>(emptyList()) }
    
    LaunchedEffect(Unit) {
        recentCalls = callLogService.getRecentCalls()
    }
    
    Column {
        TextField(
            value = phoneNumber,
            onValueChange = { phoneNumber = it },
            label = { Text("Phone Number") }
        )
        
        // Show recent calls for easy selection
        if (recentCalls.isNotEmpty()) {
            Text("Recent Calls:")
            LazyColumn {
                items(recentCalls) { call ->
                    Row(
                        modifier = Modifier
                            .fillMaxWidth()
                            .clickable {
                                phoneNumber = call.phoneNumber
                                contactName = call.displayName ?: ""
                            }
                            .padding(8.dp)
                    ) {
                        Text(call.displayName ?: "Unknown")
                        Spacer(modifier = Modifier.weight(1f))
                        Text(call.phoneNumber)
                    }
                }
            }
        }
    }
}
```

#### SMS Address Extraction
```kotlin
class SMSService @Inject constructor(
    private val context: Context
) {
    suspend fun getRecentMessagesWithAddresses(limit: Int = 50): List<MessageWithAddress> {
        return withContext(Dispatchers.IO) {
            val messages = getRecentMessages(limit)
            messages.mapNotNull { message ->
                val extractedAddress = AddressExtractor.extractAddress(message.body)
                if (extractedAddress != null) {
                    MessageWithAddress(message, extractedAddress)
                } else null
            }
        }
    }
}

object AddressExtractor {
    private val addressPatterns = listOf(
        // Full address with zip
        Regex("""(\d+\s+[A-Za-z\s]+(?:Street|St|Avenue|Ave|Road|Rd|Lane|Ln|Drive|Dr|Boulevard|Blvd|Circle|Cir|Court|Ct|Place|Pl),?\s*[A-Za-z\s]+,?\s*[A-Z]{2}\s*\d{5}(?:-\d{4})?)"""),
        // Street address only
        Regex("""(\d+\s+[A-Za-z\s]+(?:Street|St|Avenue|Ave|Road|Rd|Lane|Ln|Drive|Dr|Boulevard|Blvd|Circle|Cir|Court|Ct|Place|Pl))"""),
        // City, State ZIP
        Regex("""([A-Za-z\s]+,\s*[A-Z]{2}\s*\d{5}(?:-\d{4})?)""")
    )
    
    fun extractAddress(text: String): String? {
        for (pattern in addressPatterns) {
            val match = pattern.find(text)
            if (match != null) {
                return match.value.trim()
            }
        }
        return null
    }
}

// Custom SMS viewer with address extraction
@Composable
fun SMSAddressExtractor() {
    var messagesWithAddresses by remember { mutableStateOf<List<MessageWithAddress>>(emptyList()) }
    
    LaunchedEffect(Unit) {
        messagesWithAddresses = smsService.getRecentMessagesWithAddresses()
    }
    
    LazyColumn {
        items(messagesWithAddresses) { messageWithAddress ->
            Card(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(8.dp)
            ) {
                Column(modifier = Modifier.padding(16.dp)) {
                    Text("From: ${messageWithAddress.message.sender}")
                    Text("Message: ${messageWithAddress.message.body}")
                    Text(
                        "Extracted Address: ${messageWithAddress.address}",
                        style = MaterialTheme.typography.bodyMedium,
                        color = MaterialTheme.colorScheme.primary
                    )
                    
                    Row {
                        Button(
                            onClick = {
                                // Save address to current project/contact
                                saveAddressToApp(messageWithAddress.address)
                            }
                        ) {
                            Text("Save to App")
                        }
                        
                        Spacer(modifier = Modifier.width(8.dp))
                        
                        Button(
                            onClick = {
                                // Open in maps
                                openInMaps(messageWithAddress.address)
                            }
                        ) {
                            Text("Open in Maps")
                        }
                    }
                }
            }
        }
    }
}
```

#### Voice Command Integration
```kotlin
class VoiceCommandProcessor @Inject constructor(
    private val speechRecognizer: SpeechRecognizer,
    private val orchestratorManager: OrchestratorManager
) {
    
    fun startListening() {
        val intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
            putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
            putExtra(RecognizerIntent.EXTRA_LANGUAGE, Locale.getDefault())
            putExtra(RecognizerIntent.EXTRA_PROMPT, "Speak your command...")
        }
        
        speechRecognizer.setRecognitionListener(object : RecognitionListener {
            override fun onResults(results: Bundle?) {
                val matches = results?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
                matches?.firstOrNull()?.let { command ->
                    processVoiceCommand(command)
                }
            }
        })
        
        speechRecognizer.startListening(intent)
    }
    
    private suspend fun processVoiceCommand(command: String) {
        val request = OrchestratorRequest(
            id = UUID.randomUUID().toString(),
            type = RequestType.VOICE_COMMAND,
            data = mapOf("command" to command)
        )
        
        orchestratorManager.processRequest(request)
    }
}

// Voice command examples and their processing
class VoiceCommandExamples {
    val commands = mapOf(
        "Create project for kitchen remodel at 123 Main Street" to {
            // Extract: project_type=kitchen_remodel, address=123 Main Street
            // Route to: ProjectManagementOrchestrator.createProject()
        },
        "Clock in to Project Alpha framing phase" to {
            // Extract: action=clock_in, project=Project Alpha, phase=framing
            // Route to: TimeTrackingService.clockIn()
        },
        "Take photo of completed foundation work" to {
            // Extract: action=take_photo, subject=foundation work, status=completed
            // Route to: CameraService.captureWithTags()
        },
        "Schedule concrete delivery for Tuesday morning" to {
            // Extract: action=schedule, item=concrete delivery, time=Tuesday morning
            // Route to: ProjectManagementOrchestrator.scheduleTask()
        },
        "What's the budget status of current project?" to {
            // Extract: query=budget_status, scope=current_project
            // Route to: AnalyticsOrchestrator.getBudgetStatus()
        }
    )
}
```

#### GPS and Location Services
```kotlin
class LocationTrackingService @Inject constructor(
    private val fusedLocationClient: FusedLocationProviderClient,
    private val geofencingClient: GeofencingClient
) {
    
    suspend fun setupJobSiteGeofences(projects: List<Project>) {
        projects.forEach { project ->
            if (project.address.isNotBlank()) {
                val geofence = Geofence.Builder()
                    .setRequestId(project.id)
                    .setCircularRegion(
                        project.latitude,
                        project.longitude,
                        100f // 100 meter radius
                    )
                    .setExpirationDuration(Geofence.NEVER_EXPIRE)
                    .setTransitionTypes(
                        Geofence.GEOFENCE_TRANSITION_ENTER or 
                        Geofence.GEOFENCE_TRANSITION_EXIT
                    )
                    .build()
                
                addGeofence(geofence)
            }
        }
    }
    
    fun handleGeofenceTransition(transition: GeofenceTransition) {
        when (transition.transitionType) {
            Geofence.GEOFENCE_TRANSITION_ENTER -> {
                // User entered job site
                showJobSiteOptions(transition.projectId)
            }
            Geofence.GEOFENCE_TRANSITION_EXIT -> {
                // User left job site
                promptTimeClockOut(transition.projectId)
            }
        }
    }
    
    @Composable
    private fun showJobSiteOptions(projectId: String) {
        AlertDialog(
            onDismissRequest = { },
            title = { Text("Arrived at Job Site") },
            text = { Text("You've arrived at ${getProjectName(projectId)}. What would you like to do?") },
            confirmButton = {
                Button(onClick = { clockInToProject(projectId) }) {
                    Text("Clock In")
                }
            },
            dismissButton = {
                Button(onClick = { openProjectDashboard(projectId) }) {
                    Text("View Project")
                }
            }
        )
    }
}
```

---

## 🏗️ Pre-loaded Construction Data

### 2025 Labor Rates Database

```kotlin
object LaborRates2025 {
    // All rates in USD per hour, updated for 2025 market conditions
    const val GENERAL_LABORER = 22.00
    const val SKILLED_LABORER = 28.00
    const val CARPENTER_FRAMER = 32.00
    const val FINISH_CARPENTER = 38.00
    const val ELECTRICIAN = 45.00
    const val PLUMBER = 40.00
    const val HVAC_TECHNICIAN = 38.00
    const val MASON = 35.00
    const val ROOFER = 30.00
    const val PAINTER = 25.00
    const val FLOORING_INSTALLER = 28.00
    const val TILE_SETTER = 32.00
    const val DRYWALL_INSTALLER = 25.00
    const val INSULATION_INSTALLER = 24.00
    const val CONCRETE_FINISHER = 35.00
    const val EXCAVATOR_OPERATOR = 40.00
    const val CRANE_OPERATOR = 52.00
    const val PROJECT_MANAGER = 65.00
    const val SUPERINTENDENT = 55.00
    const val FOREMAN = 45.00
    
    // Regional multipliers for different markets
    val regionalMultipliers = mapOf(
        "San Francisco Bay Area" to 1.8,
        "New York City" to 1.7,
        "Seattle" to 1.4,
        "Boston" to 1.3,
        "Denver" to 1.2,
        "Austin" to 1.1,
        "National Average" to 1.0,
        "Atlanta" to 0.95,
        "Phoenix" to 0.9,
        "Rural Areas" to 0.8
    )
    
    fun getAdjustedRate(baseRate: Double, region: String): Double {
        val multiplier = regionalMultipliers[region] ?: 1.0
        return baseRate * multiplier
    }
}
```

### 2025 Material Costs Database

```kotlin
object MaterialCosts2025 {
    // Lumber prices (per piece, current market rates)
    const val LUMBER_2X4_8FT = 5.25
    const val LUMBER_2X6_8FT = 8.50
    const val LUMBER_2X8_8FT = 12.75
    const val LUMBER_2X10_8FT = 18.50
    const val PLYWOOD_3_4_INCH = 42.00 // per sheet
    const val OSB_7_16_INCH = 28.00 // per sheet
    
    // Concrete and masonry
    const val CONCRETE_READY_MIX = 135.00 // per cubic yard
    const val REBAR_GRADE_60 = 0.75 // per linear foot
    const val CONCRETE_BLOCK_8INCH = 3.25 // per block
    
    // Electrical materials
    const val ROMEX_12_2_WIRE = 0.95 // per linear foot
    const val ROMEX_14_2_WIRE = 0.75 // per linear foot
    const val ELECTRICAL_BOX_SINGLE = 1.85 // each
    const val ELECTRICAL_PANEL_200AMP = 325.00 // each
    
    // Plumbing materials
    const val PVC_PIPE_3_4_INCH = 0.65 // per linear foot
    const val PEX_PIPE_1_2_INCH = 0.55 // per linear foot
    const val COPPER_PIPE_3_4_INCH = 3.25 // per linear foot
    
    // Drywall and finishing
    const val DRYWALL_1_2_INCH_4X8 = 14.50 // per sheet
    const val JOINT_COMPOUND = 18.75 // per 5-gallon bucket
    const val DRYWALL_TAPE = 3.50 // per roll
    
    // Roofing materials
    const val ASPHALT_SHINGLES_ARCHITECTURAL = 125.00 // per square (100 sq ft)
    const val METAL_ROOFING_STANDING_SEAM = 485.00 // per square
    const val ROOFING_UNDERLAYMENT = 65.00 // per square
    
    // Flooring materials
    const val HARDWOOD_FLOORING_OAK = 12.50 // per sq ft
    const val LUXURY_VINYL_PLANK = 4.25 // per sq ft
    const val CERAMIC_TILE_12X12 = 3.85 // per sq ft
    const val CARPET_MEDIUM_GRADE = 2.75 // per sq ft
    
    // Paint and finishes
    const val INTERIOR_PAINT_PREMIUM = 58.00 // per gallon
    const val EXTERIOR_PAINT_PREMIUM = 65.00 // per gallon
    const val PRIMER = 45.00 // per gallon
    
    // Regional price adjustments
    val regionalPriceMultipliers = mapOf(
        "Hawaii" to 1.6,
        "Alaska" to 1.5,
        "California" to 1.3,
        "New York" to 1.2,
        "Washington" to 1.15,
        "National Average" to 1.0,
        "Texas" to 0.95,
        "Midwest" to 0.9,
        "Southeast" to 0.85
    )
    
    fun getAdjustedPrice(basePrice: Double, region: String): Double {
        val multiplier = regionalPriceMultipliers[region] ?: 1.0
        return basePrice * multiplier
    }
}
```

### Cost Per Square Foot Database

```kotlin
object CostPerSquareFoot2025 {
    // Residential new construction costs (per sq ft)
    val residentialNewConstruction = mapOf(
        "site_preparation" to CostRange(2.50, 4.50), // varies by terrain
        "foundation_slab" to CostRange(8.00, 12.00),
        "foundation_basement" to CostRange(15.00, 25.00),
        "framing_stick_built" to CostRange(12.00, 18.00),
        "framing_engineered" to CostRange(16.00, 24.00),
        "roofing_asphalt" to CostRange(8.00, 12.00),
        "roofing_metal" to CostRange(12.00, 20.00),
        "electrical_basic" to CostRange(4.50, 7.00),
        "electrical_smart_home" to CostRange(8.00, 12.00),
        "plumbing_basic" to CostRange(3.50, 6.00),
        "plumbing_luxury" to CostRange(7.00, 12.00),
        "hvac_standard" to CostRange(6.00, 10.00),
        "hvac_high_efficiency" to CostRange(12.00, 18.00),
        "insulation_standard" to CostRange(2.00, 3.50),
        "insulation_high_performance" to CostRange(4.00, 6.50),
        "drywall_basic" to CostRange(2.25, 3.75),
        "drywall_textured" to CostRange(3.50, 5.50),
        "flooring_vinyl" to CostRange(3.00, 6.00),
        "flooring_hardwood" to CostRange(8.00, 18.00),
        "flooring_tile" to CostRange(5.00, 15.00),
        "interior_paint_basic" to CostRange(2.00, 3.50),
        "interior_paint_premium" to CostRange(3.50, 6.00),
        "kitchen_basic" to CostRange(75.00, 125.00),
        "kitchen_mid_grade" to CostRange(125.00, 200.00),
        "kitchen_high_end" to CostRange(200.00, 400.00),
        "bathroom_basic" to CostRange(85.00, 150.00),
        "bathroom_luxury" to CostRange(150.00, 350.00)
    )
    
    // Remodeling costs (typically 20-40% higher than new construction)
    val remodelingPremium = 1.30 // 30% premium for remodeling work
    
    data class CostRange(val low: Double, val high: Double) {
        val average: Double get() = (low + high) / 2
        
        fun getAdjustedCost(squareFootage: Double, complexityFactor: Double = 1.0): Double {
            return average * complexityFactor * getSquareFootageMultiplier(squareFootage)
        }
    }
    
    private fun getSquareFootageMultiplier(squareFootage: Double): Double {
        return when {
            squareFootage < 1000 -> 1.15 // Small projects have higher per-sq-ft costs
            squareFootage < 1500 -> 1.05
            squareFootage < 2500 -> 1.0
            squareFootage < 4000 -> 0.95
            else -> 0.90 // Economies of scale for larger projects
        }
    }
}
```

---

## 📋 Project Lifecycle Templates

### Residential New Construction Template

```kotlin
class ResidentialNewConstructionTemplate {
    
    fun generateProjectTemplate(
        squareFootage: Double,
        stories: Int = 1,
        complexity: ComplexityLevel = ComplexityLevel.STANDARD
    ): ProjectTemplate {
        
        val baseMultiplier = calculateBaseMultiplier(squareFootage, stories, complexity)
        
        return ProjectTemplate(
            name = "Residential New Construction",
            phases = listOf(
                createPreConstructionPhase(baseMultiplier),
                createSitePreparationPhase(baseMultiplier),
                createFoundationPhase(baseMultiplier),
                createFramingPhase(baseMultiplier),
                createMechanicalRoughInPhase(baseMultiplier),
                createInsulationDrywallPhase(baseMultiplier),
                createInteriorFinishingPhase(baseMultiplier),
                createExteriorFinishingPhase(baseMultiplier),
                createFinalPhase(baseMultiplier)
            )
        )
    }
    
    private fun createPreConstructionPhase(multiplier: Double): ProjectPhase {
        return ProjectPhase(
            name = "Pre-Construction",
            description = "Planning, permits, and project setup",
            estimatedDuration = (14 * multiplier).toInt(), // days
            tasks = listOf(
                TaskTemplate(
                    name = "Obtain Building Permits",
                    category = TaskCategory.PERMITS,
                    estimatedHours = (16 * multiplier).toFloat(),
                    laborRate = LaborRates2025.PROJECT_MANAGER,
                    materials = listOf("Permit fees", "Plan review fees"),
                    description = "Submit plans and obtain all required building permits"
                ),
                TaskTemplate(
                    name = "Site Survey and Engineering",
                    category = TaskCategory.SURVEY,
                    estimatedHours = (8 * multiplier).toFloat(),
                    laborRate = 125.0, // Surveyor rate
                    materials = listOf("Survey stakes", "Engineering reports"),
                    description = "Professional site survey and soil analysis"
                ),
                TaskTemplate(
                    name = "Utility Connections Planning",
                    category = TaskCategory.UTILITIES,
                    estimatedHours = (12 * multiplier).toFloat(),
                    laborRate = LaborRates2025.PROJECT_MANAGER,
                    materials = listOf("Utility connection fees"),
                    description = "Coordinate water, sewer, electric, gas connections"
                ),
                TaskTemplate(
                    name = "Material Ordering and Scheduling",
                    category = TaskCategory.LOGISTICS,
                    estimatedHours = (20 * multiplier).toFloat(),
                    laborRate = LaborRates2025.PROJECT_MANAGER,
                    materials = emptyList(),
                    description = "Order materials and schedule deliveries"
                )
            )
        )
    }
    
    private fun createSitePreparationPhase(multiplier: Double): ProjectPhase {
        return ProjectPhase(
            name = "Site Preparation",
            description = "Clear and prepare building site",
            estimatedDuration = (7 * multiplier).toInt(),
            tasks = listOf(
                TaskTemplate(
                    name = "Site Clearing and Demolition",
                    category = TaskCategory.SITE_PREPARATION,
                    estimatedHours = (16 * multiplier).toFloat(),
                    laborRate = LaborRates2025.EXCAVATOR_OPERATOR,
                    equipment = listOf("Bulldozer", "Excavator", "Dump truck"),
                    materials = listOf("Disposal fees"),
                    description = "Clear vegetation, remove existing structures"
                ),
                TaskTemplate(
                    name = "Rough Grading",
                    category = TaskCategory.SITE_PREPARATION,
                    estimatedHours = (12 * multiplier).toFloat(),
                    laborRate = LaborRates2025.EXCAVATOR_OPERATOR,
                    equipment = listOf("Bulldozer", "Compactor"),
                    materials = listOf("Fill dirt", "Gravel"),
                    description = "Grade site to proper elevations and drainage"
                ),
                TaskTemplate(
                    name = "Temporary Utilities Setup",
                    category = TaskCategory.UTILITIES,
                    estimatedHours = (6 * multiplier).toFloat(),
                    laborRate = LaborRates2025.ELECTRICIAN,
                    materials = listOf("Temporary pole", "Electrical panel", "Water meter"),
                    description = "Install temporary power and water for construction"
                ),
                TaskTemplate(
                    name = "Erosion Control Installation",
                    category = TaskCategory.SITE_PREPARATION,
                    estimatedHours = (4 * multiplier).toFloat(),
                    laborRate = LaborRates2025.GENERAL_LABORER,
                    materials = listOf("Silt fence", "Hay bales", "Plastic sheeting"),
                    description = "Install erosion and sediment control measures"
                )
            )
        )
    }
    
    private fun createFoundationPhase(multiplier: Double): ProjectPhase {
        return ProjectPhase(
            name = "Foundation",
            description = "Excavation and foundation construction",
            estimatedDuration = (10 * multiplier).toInt(),
            tasks = listOf(
                TaskTemplate(
                    name = "Foundation Excavation",
                    category = TaskCategory.EXCAVATION,
                    estimatedHours = (20 * multiplier).toFloat(),
                    laborRate = LaborRates2025.EXCAVATOR_OPERATOR,
                    equipment = listOf("Excavator", "Laser level"),
                    materials = listOf("Excavation permits"),
                    description = "Excavate for footings and foundation walls"
                ),
                TaskTemplate(
                    name = "Footing Installation",
                    category = TaskCategory.CONCRETE,
                    estimatedHours = (16 * multiplier).toFloat(),
                    laborRate = LaborRates2025.CONCRETE_FINISHER,
                    materials = listOf("Concrete", "Rebar", "Forms"),
                    description = "Install footings and foundation forms"
                ),
                TaskTemplate(
                    name = "Foundation Wall Pour",
                    category = TaskCategory.CONCRETE,
                    estimatedHours = (24 * multiplier).toFloat(),
                    laborRate = LaborRates2025.CONCRETE_FINISHER,
                    equipment = listOf("Concrete pump", "Vibrator"),
                    materials = listOf("Concrete", "Anchor bolts", "Forms"),
                    description = "Pour concrete foundation walls"
                ),
                TaskTemplate(
                    name = "Waterproofing and Drainage",
                    category = TaskCategory.WATERPROOFING,
                    estimatedHours = (12 * multiplier).toFloat(),
                    laborRate = LaborRates2025.SKILLED_LABORER,
                    materials = listOf("Waterproof membrane", "Drain tile", "Gravel"),
                    description = "Apply waterproofing and install foundation drainage"
                ),
                TaskTemplate(
                    name = "Backfill and Compaction",
                    category = TaskCategory.SITE_PREPARATION,
                    estimatedHours = (8 * multiplier).toFloat(),
                    laborRate = LaborRates2025.EXCAVATOR_OPERATOR,
                    equipment = listOf("Compactor", "Excavator"),
                    materials = listOf("Backfill material"),
                    description = "Backfill around foundation and compact"
                )
            )
        )
    }
    
    // Continue with remaining phases...
    // (Framing, Mechanical, Interior, Exterior, Final phases would follow similar patterns)
}

enum class ComplexityLevel {
    SIMPLE,     // Basic rectangular home, standard finishes
    STANDARD,   // Moderate complexity, mixed finishes
    COMPLEX,    // Multiple levels, angles, high-end finishes
    LUXURY      // Custom design, premium everything
}

data class TaskTemplate(
    val name: String,
    val category: TaskCategory,
    val estimatedHours: Float,
    val laborRate: Double,
    val equipment: List<String> = emptyList(),
    val materials: List<String> = emptyList(),
    val description: String,
    val dependencies: List<String> = emptyList(),
    val criticalPath: Boolean = false
) {
    val estimatedCost: Double
        get() = estimatedHours * laborRate
    
    val estimatedDuration: Int
        get() = (estimatedHours / 8).toInt().coerceAtLeast(1) // Convert hours to days
}
```

### Kitchen Remodeling Template

```kotlin
class KitchenRemodelingTemplate {
    
    fun generateKitchenTemplate(
        kitchenSize: KitchenSize,
        upgradeLevel: UpgradeLevel
    ): ProjectTemplate {
        
        val sizeMultiplier = when (kitchenSize) {
            KitchenSize.SMALL -> 0.8      // Under 100 sq ft
            KitchenSize.MEDIUM -> 1.0     // 100-200 sq ft
            KitchenSize.LARGE -> 1.4      // 200-300 sq ft
            KitchenSize.EXTRA_LARGE -> 1.8 // Over 300 sq ft
        }
        
        val upgradeMultiplier = when (upgradeLevel) {
            UpgradeLevel.BUDGET -> 0.7
            UpgradeLevel.MID_RANGE -> 1.0
            UpgradeLevel.HIGH_END -> 1.6
            UpgradeLevel.LUXURY -> 2.5
        }
        
        val multiplier = sizeMultiplier * upgradeMultiplier
        
        return ProjectTemplate(
            name = "Kitchen Remodeling",
            estimatedDuration = (21 * multiplier).toInt(), // Total project days
            phases = listOf(
                createKitchenDemolitionPhase(multiplier),
                createKitchenRoughInPhase(multiplier),
                createKitchenDrywallPhase(multiplier),
                createKitchenFlooringPhase(multiplier),
                createKitchenCabinetPhase(multiplier, upgradeLevel),
                createKitchenCountertopPhase(multiplier, upgradeLevel),
                createKitchenAppliancePhase(multiplier, upgradeLevel),
                createKitchenFinalPhase(multiplier)
            )
        )
    }
    
    private fun createKitchenDemolitionPhase(multiplier: Double): ProjectPhase {
        return ProjectPhase(
            name = "Demolition and Disposal",
            estimatedDuration = (3 * multiplier).toInt(),
            tasks = listOf(
                TaskTemplate(
                    name = "Remove Existing Cabinets",
                    category = TaskCategory.DEMOLITION,
                    estimatedHours = (8 * multiplier).toFloat(),
                    laborRate = LaborRates2025.GENERAL_LABORER,
                    equipment = listOf("Reciprocating saw", "Pry bars", "Dumpster"),
                    description = "Carefully remove existing cabinets for disposal"
                ),
                TaskTemplate(
                    name = "Remove Countertops and Appliances",
                    category = TaskCategory.DEMOLITION,
                    estimatedHours = (6 * multiplier).toFloat(),
                    laborRate = LaborRates2025.GENERAL_LABORER,
                    equipment = listOf("Appliance dolly", "Tools"),
                    description = "Remove existing countertops and disconnect appliances"
                ),
                TaskTemplate(
                    name = "Flooring Removal",
                    category = TaskCategory.DEMOLITION,
                    estimatedHours = (4 * multiplier).toFloat(),
                    laborRate = LaborRates2025.GENERAL_LABORER,
                    equipment = listOf("Floor scraper", "Hammer drill"),
                    description = "Remove existing flooring to subfloor"
                ),
                TaskTemplate(
                    name = "Wall Preparation",
                    category = TaskCategory.DEMOLITION,
                    estimatedHours = (4 * multiplier).toFloat(),
                    laborRate = LaborRates2025.GENERAL_LABORER,
                    description = "Remove tile, wallpaper, prepare walls for new finishes"
                )
            )
        )
    }
    
    private fun createKitchenCabinetPhase(multiplier: Double, upgradeLevel: UpgradeLevel): ProjectPhase {
        val cabinetCost = when (upgradeLevel) {
            UpgradeLevel.BUDGET -> 8000.0
            UpgradeLevel.MID_RANGE -> 15000.0
            UpgradeLevel.HIGH_END -> 25000.0
            UpgradeLevel.LUXURY -> 45000.0
        } * multiplier
        
        return ProjectPhase(
            name = "Cabinet Installation",
            estimatedDuration = (5 * multiplier).toInt(),
            tasks = listOf(
                TaskTemplate(
                    name = "Install Base Cabinets",
                    category = TaskCategory.INTERIOR_FINISHING,
                    estimatedHours = (16 * multiplier).toFloat(),
                    laborRate = LaborRates2025.FINISH_CARPENTER,
                    materials = listOf("Base cabinets: $${String.format("%.0f", cabinetCost * 0.6)}"),
                    description = "Install and level base cabinet boxes"
                ),
                TaskTemplate(
                    name = "Install Wall Cabinets",
                    category = TaskCategory.INTERIOR_FINISHING,
                    estimatedHours = (12 * multiplier).toFloat(),
                    laborRate = LaborRates2025.FINISH_CARPENTER,
                    materials = listOf("Wall cabinets: $${String.format("%.0f", cabinetCost * 0.4)}"),
                    description = "Install upper wall cabinets"
                ),
                TaskTemplate(
                    name = "Install Cabinet Hardware",
                    category = TaskCategory.INTERIOR_FINISHING,
                    estimatedHours = (6 * multiplier).toFloat(),
                    laborRate = LaborRates2025.FINISH_CARPENTER,
                    materials = listOf("Handles", "Hinges", "Drawer slides"),
                    description = "Install all cabinet doors, drawers, and hardware"
                )
            )
        )
    }
}

enum class KitchenSize { SMALL, MEDIUM, LARGE, EXTRA_LARGE }
enum class UpgradeLevel { BUDGET, MID_RANGE, HIGH_END, LUXURY }
```

### Bathroom Remodeling Template

```kotlin
class BathroomRemodelingTemplate {
    
    fun generateBathroomTemplate(
        bathroomType: BathroomType,
        upgradeLevel: UpgradeLevel
    ): ProjectTemplate {
        
        val typeMultiplier = when (bathroomType) {
            BathroomType.POWDER_ROOM -> 0.6
            BathroomType.HALF_BATH -> 0.7
            BathroomType.FULL_BATH -> 1.0
            BathroomType.MASTER_BATH -> 1.6
            BathroomType.JACK_AND_JILL -> 1.3
        }
        
        val upgradeMultiplier = when (upgradeLevel) {
            UpgradeLevel.BUDGET -> 0.8
            UpgradeLevel.MID_RANGE -> 1.0
            UpgradeLevel.HIGH_END -> 1.8
            UpgradeLevel.LUXURY -> 3.0
        }
        
        val multiplier = typeMultiplier * upgradeMultiplier
        
        return ProjectTemplate(
            name = "Bathroom Remodeling - ${bathroomType.displayName}",
            estimatedDuration = (14 * multiplier).toInt(),
            phases = listOf(
                createBathroomDemolitionPhase(multiplier),
                createBathroomRoughInPhase(multiplier),
                createBathroomWaterproofingPhase(multiplier),
                createBathroomTilePhase(multiplier, upgradeLevel),
                createBathroomVanityPhase(multiplier, upgradeLevel),
                createBathroomFixturePhase(multiplier, upgradeLevel),
                createBathroomFinalPhase(multiplier)
            )
        )
    }
    
    private fun createBathroomTilePhase(multiplier: Double, upgradeLevel: UpgradeLevel): ProjectPhase {
        val tileCostPerSqFt = when (upgradeLevel) {
            UpgradeLevel.BUDGET -> 3.50
            UpgradeLevel.MID_RANGE -> 8.00
            UpgradeLevel.HIGH_END -> 15.00
            UpgradeLevel.LUXURY -> 25.00
        }
        
        return ProjectPhase(
            name = "Tile Installation",
            estimatedDuration = (6 * multiplier).toInt(),
            tasks = listOf(
                TaskTemplate(
                    name = "Floor Tile Installation",
                    category = TaskCategory.FLOORING,
                    estimatedHours = (16 * multiplier).toFloat(),
                    laborRate = LaborRates2025.TILE_SETTER,
                    materials = listOf(
                        "Floor tile: $${String.format("%.2f", tileCostPerSqFt)}/sq ft",
                        "Tile adhesive",
                        "Grout",
                        "Tile spacers"
                    ),
                    description = "Install floor tile with proper waterproofing"
                ),
                TaskTemplate(
                    name = "Wall Tile Installation",
                    category = TaskCategory.INTERIOR_FINISHING,
                    estimatedHours = (20 * multiplier).toFloat(),
                    laborRate = LaborRates2025.TILE_SETTER,
                    materials = listOf(
                        "Wall tile: $${String.format("%.2f", tileCostPerSqFt * 0.8)}/sq ft",
                        "Tile adhesive",
                        "Grout",
                        "Trim pieces"
                    ),
                    description = "Install wall tile in shower and wet areas"
                ),
                TaskTemplate(
                    name = "Tile Finishing and Sealing",
                    category = TaskCategory.INTERIOR_FINISHING,
                    estimatedHours = (8 * multiplier).toFloat(),
                    laborRate = LaborRates2025.TILE_SETTER,
                    materials = listOf("Grout sealer", "Caulk", "Cleaning supplies"),
                    description = "Clean, seal, and finish all tile work"
                )
            )
        )
    }
}

enum class BathroomType(val displayName: String) {
    POWDER_ROOM("Powder Room"),
    HALF_BATH("Half Bath"),
    FULL_BATH("Full Bathroom"),
    MASTER_BATH("Master Bathroom"),
    JACK_AND_JILL("Jack and Jill Bath")
}
```

---

## 🏛️ Code Architecture

### Clean Architecture Implementation

```kotlin
// Domain Layer - Core Business Logic
// Entity classes represent core business concepts

data class Project(
    val id: String = UUID.randomUUID().toString(),
    val name: String,
    val type: ProjectType,
    val clientId: String,
    val address: String,
    val squareFootage: Double,
    val estimatedCost: Double,
    val actualCost: Double = 0.0,
    val estimatedDuration: Int, // days
    val status: ProjectStatus,
    val startDate: Date? = null,
    val endDate: Date? = null,
    val completionPercentage: Float = 0f,
    val phases: List<ProjectPhase> = emptyList(),
    val createdAt: Date = Date(),
    val updatedAt: Date = Date()
)

data class Task(
    val id: String = UUID.randomUUID().toString(),
    val projectId: String,
    val name: String,
    val description: String,
    val category: TaskCategory,
    val phase: String,
    val estimatedHours: Float,
    val actualHours: Float = 0f,
    val laborRate: Double,
    val estimatedCost: Double,
    val actualCost: Double = 0.0,
    val status: TaskStatus,
    val assignedTo: String? = null,
    val dependencies: List<String> = emptyList(),
    val startDate: Date? = null,
    val endDate: Date? = null,
    val completedDate: Date? = null,
    val photos: List<String> = emptyList(),
    val notes: String = ""
)

data class Contact(
    val id: String = UUID.randomUUID().toString(),
    val name: String,
    val phone: String,
    val email: String = "",
    val address: String = "",
    val company: String = "",
    val contactType: ContactType,
    val source: String = "", // "recent_call", "manual", "sms", etc.
    val notes: String = "",
    val projects: List<String> = emptyList(),
    val createdAt: Date = Date(),
    val updatedAt: Date = Date()
)

// Use Cases - Application Logic
interface ProjectRepository {
    suspend fun insertProject(project: Project): Project
    suspend fun updateProject(project: Project): Project
    suspend fun getProjectById(id: String): Project?
    suspend fun getAllProjects(): List<Project>
    suspend fun searchProjects(query: String): List<Project>
    suspend fun getProjectsByStatus(status: ProjectStatus): List<Project>
    suspend fun deleteProject(id: String): Boolean
}

class CreateProjectUseCase @Inject constructor(
    private val projectRepository: ProjectRepository,
    private val templateService: TemplateService,
    private val costCalculationService: CostCalculationService
) {
    suspend operator fun invoke(
        name: String,
        type: ProjectType,
        clientId: String,
        address: String,
        squareFootage: Double
    ): Result<Project> {
        return try {
            // Generate project template based on type and size
            val template = templateService.getTemplate(type, squareFootage)
            
            // Calculate estimated costs
            val estimatedCost = costCalculationService.calculateProjectCost(template, squareFootage)
            
            // Create project
            val project = Project(
                name = name,
                type = type,
                clientId = clientId,
                address = address,
                squareFootage = squareFootage,
                estimatedCost = estimatedCost.totalCost,
                estimatedDuration = estimatedCost.duration,
                status = ProjectStatus.PLANNING,
                phases = template.phases
            )
            
            val savedProject = projectRepository.insertProject(project)
            Result.success(savedProject)
            
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

### Repository Pattern Implementation

```kotlin
// Data Layer - Repository Implementation
@Singleton
class ProjectRepositoryImpl @Inject constructor(
    private val projectDao: ProjectDao,
    private val remoteDataSource: ProjectRemoteDataSource,
    private val networkManager: NetworkManager
) : ProjectRepository {
    
    override suspend fun insertProject(project: Project): Project {
        return withContext(Dispatchers.IO) {
            // Save locally first
            val localProject = projectDao.insertProject(project.toEntity())
            
            // Sync to remote if network available
            if (networkManager.isConnected()) {
                try {
                    val remoteProject = remoteDataSource.createProject(project)
                    // Update local with remote ID if different
                    projectDao.updateProject(remoteProject.toEntity())
                    remoteProject
                } catch (e: Exception) {
                    // Mark for later sync
                    projectDao.markForSync(project.id, SyncAction.CREATE)
                    localProject.toDomain()
                }
            } else {
                // Mark for later sync
                projectDao.markForSync(project.id, SyncAction.CREATE)
                localProject.toDomain()
            }
        }
    }
    
    override suspend fun getAllProjects(): List<Project> {
        return withContext(Dispatchers.IO) {
            // Always return local data for immediate response
            val localProjects = projectDao.getAllProjects().map { it.toDomain() }
            
            // Sync in background if connected
            if (networkManager.isConnected()) {
                launch {
                    syncProjects()
                }
            }
            
            localProjects
        }
    }
    
    private suspend fun syncProjects() {
        try {
            // Get pending sync actions
            val pendingActions = projectDao.getPendingSyncActions()
            
            pendingActions.forEach { action ->
                when (action.type) {
                    SyncAction.CREATE -> {
                        val project = projectDao.getProjectById(action.entityId)?.toDomain()
                        if (project != null) {
                            remoteDataSource.createProject(project)
                            projectDao.clearSyncAction(action.id)
                        }
                    }
                    SyncAction.UPDATE -> {
                        val project = projectDao.getProjectById(action.entityId)?.toDomain()
                        if (project != null) {
                            remoteDataSource.updateProject(project)
                            projectDao.clearSyncAction(action.id)
                        }
                    }
                    SyncAction.DELETE -> {
                        remoteDataSource.deleteProject(action.entityId)
                        projectDao.clearSyncAction(action.id)
                    }
                }
            }
            
            // Pull latest changes from remote
            val remoteProjects = remoteDataSource.getAllProjects()
            remoteProjects.forEach { project ->
                projectDao.insertOrUpdateProject(project.toEntity())