# VS Code ExtHost Interface Documentation

This document provides comprehensive documentation for all ExtHost*Shape interfaces in VS Code's extension protocol. ExtHost interfaces define the API surface that runs on the extension host process side, handling communication from the main VS Code process.

## Table of Contents

1. [Status Bar and UI](#status-bar-and-ui)
2. [Webviews and Custom Editors](#webviews-and-custom-editors)
3. [AI and Language Models](#ai-and-language-models)
4. [Chat and Agents](#chat-and-agents)
5. [Commands and Configuration](#commands-and-configuration)
6. [Documents and Editors](#documents-and-editors)
7. [Tree Views and Workspace](#tree-views-and-workspace)
8. [File System and Storage](#file-system-and-storage)
9. [Authentication and Security](#authentication-and-security)
10. [Language Features](#language-features)
11. [Quick Open and Telemetry](#quick-open-and-telemetry)
12. [Terminal](#terminal)
13. [Source Control](#source-control)
14. [Tasks and Debugging](#tasks-and-debugging)
15. [Notebook Support](#notebook-support)
16. [Testing](#testing)
17. [Tunneling and Network](#tunneling-and-network)
18. [Theming and Localization](#theming-and-localization)
19. [Data Channels and MCP](#data-channels-and-mcp)

---

## Status Bar and UI

### ExtHostStatusBarShape

Handles status bar item operations in the extension host.

```typescript
export interface ExtHostStatusBarShape {
	$acceptStaticEntries(added?: StatusBarItemDto[]): void;
	$provideTooltip(entryId: string, cancellation: CancellationToken): Promise<string | IMarkdownString | undefined>;
}
```

**Methods:**
- `$acceptStaticEntries`: Accepts static status bar entries that have been added
- `$provideTooltip`: Provides tooltip text for a status bar entry

**Usage Context:** Extension-provided status bar items that need dynamic tooltips or static initialization.

---

## Webviews and Custom Editors

### ExtHostWebviewsShape

Manages webview communication and events.

```typescript
export interface ExtHostWebviewsShape {
	$onMessage(handle: WebviewHandle, jsonSerializedMessage: string, buffers: SerializableObjectWithBuffers<VSBuffer[]>): void;
	$onMissingCsp(handle: WebviewHandle, extensionId: string): void;
}
```

**Methods:**
- `$onMessage`: Handles messages received from webview content
- `$onMissingCsp`: Notifies when Content Security Policy is missing

**Usage Context:** Extensions that create webviews and need to handle bidirectional communication.

### ExtHostWebviewPanelsShape

Manages webview panel lifecycle and state changes.

```typescript
export interface ExtHostWebviewPanelsShape {
	$onDidChangeWebviewPanelViewStates(newState: WebviewPanelViewStateData): void;
	$onDidDisposeWebviewPanel(handle: WebviewHandle): Promise<void>;
	$deserializeWebviewPanel(
		newWebviewHandle: WebviewHandle,
		viewType: string,
		initData: {
			title: string;
			state: any;
			webviewOptions: IWebviewContentOptions;
			panelOptions: IWebviewPanelOptions;
			active: boolean;
		},
		position: EditorGroupColumn,
	): Promise<void>;
}
```

**Methods:**
- `$onDidChangeWebviewPanelViewStates`: Notifies of view state changes (visibility, active state)
- `$onDidDisposeWebviewPanel`: Handles panel disposal
- `$deserializeWebviewPanel`: Restores webview panels from saved state

**Usage Context:** Extensions providing custom editor panels or tool windows.

### ExtHostCustomEditorsShape

Handles custom editor operations including document management and editing.

```typescript
export interface ExtHostCustomEditorsShape {
	$resolveCustomEditor(
		resource: UriComponents,
		newWebviewHandle: WebviewHandle,
		viewType: string,
		initData: {
			title: string;
			contentOptions: IWebviewContentOptions;
			options: IWebviewPanelOptions;
			active: boolean;
		},
		position: EditorGroupColumn,
		cancellation: CancellationToken
	): Promise<void>;
	$createCustomDocument(resource: UriComponents, viewType: string, backupId: string | undefined, untitledDocumentData: VSBuffer | undefined, cancellation: CancellationToken): Promise<{ editable: boolean }>;
	$disposeCustomDocument(resource: UriComponents, viewType: string): Promise<void>;
	
	$undo(resource: UriComponents, viewType: string, editId: number, isDirty: boolean): Promise<void>;
	$redo(resource: UriComponents, viewType: string, editId: number, isDirty: boolean): Promise<void>;
	$revert(resource: UriComponents, viewType: string, cancellation: CancellationToken): Promise<void>;
	$disposeEdits(resourceComponents: UriComponents, viewType: string, editIds: number[]): void;
	
	$onSave(resource: UriComponents, viewType: string, cancellation: CancellationToken): Promise<void>;
	$onSaveAs(resource: UriComponents, viewType: string, targetResource: UriComponents, cancellation: CancellationToken): Promise<void>;
	
	$backup(resource: UriComponents, viewType: string, cancellation: CancellationToken): Promise<string>;
	
	$onMoveCustomEditor(handle: WebviewHandle, newResource: UriComponents, viewType: string): Promise<void>;
}
```

**Methods:**
- `$resolveCustomEditor`: Creates and initializes a custom editor
- `$createCustomDocument`: Creates the underlying document model
- `$disposeCustomDocument`: Cleans up document resources
- `$undo`/`$redo`: Handles undo/redo operations
- `$revert`: Reverts document to last saved state
- `$onSave`/`$onSaveAs`: Handles save operations
- `$backup`: Creates backup for crash recovery
- `$onMoveCustomEditor`: Handles file moves/renames

**Usage Context:** Extensions providing custom editors for specific file types (e.g., visual editors, binary file viewers).

### ExtHostWebviewViewsShape

Manages webview view containers in sidebars or panels.

```typescript
export interface ExtHostWebviewViewsShape {
	$resolveWebviewView(webviewHandle: WebviewHandle, viewType: string, title: string | undefined, state: any, cancellation: CancellationToken): Promise<void>;
	$onDidChangeWebviewViewVisibility(webviewHandle: WebviewHandle, visible: boolean): void;
	$disposeWebviewView(webviewHandle: WebviewHandle): void;
}
```

**Methods:**
- `$resolveWebviewView`: Creates and initializes a webview view
- `$onDidChangeWebviewViewVisibility`: Notifies of visibility changes
- `$disposeWebviewView`: Cleans up view resources

**Usage Context:** Extensions providing custom views in Explorer, SCM, or other view containers.

### ExtHostEditorInsetsShape

Handles editor insets (inline webviews within text editors).

```typescript
export interface ExtHostEditorInsetsShape {
	$onDidDispose(handle: number): void;
	$onDidReceiveMessage(handle: number, message: any): void;
}
```

**Methods:**
- `$onDidDispose`: Notifies when an inset is disposed
- `$onDidReceiveMessage`: Handles messages from inset content

**Usage Context:** Extensions adding inline widgets or decorations within text editors.

---

## AI and Language Models

### ExtHostSpeechShape

Manages speech-to-text, text-to-speech, and keyword recognition capabilities.

```typescript
export interface ExtHostSpeechShape {
	$createSpeechToTextSession(handle: number, session: number, language?: string): Promise<void>;
	$cancelSpeechToTextSession(session: number): Promise<void>;
	
	$createTextToSpeechSession(handle: number, session: number, language?: string): Promise<void>;
	$synthesizeSpeech(session: number, text: string): Promise<void>;
	$cancelTextToSpeechSession(session: number): Promise<void>;
	
	$createKeywordRecognitionSession(handle: number, session: number): Promise<void>;
	$cancelKeywordRecognitionSession(session: number): Promise<void>;
}
```

**Methods:**
- `$createSpeechToTextSession`: Initializes speech recognition
- `$cancelSpeechToTextSession`: Cancels speech recognition
- `$createTextToSpeechSession`: Initializes text-to-speech
- `$synthesizeSpeech`: Converts text to speech
- `$cancelTextToSpeechSession`: Cancels speech synthesis
- `$createKeywordRecognitionSession`: Initializes keyword detection
- `$cancelKeywordRecognitionSession`: Cancels keyword detection

**Usage Context:** Extensions providing voice interaction or accessibility features.

### ExtHostLanguageModelsShape

Manages language model access and communication.

```typescript
export interface ExtHostLanguageModelsShape {
	$prepareLanguageModelProvider(vendor: string, options: { silent: boolean }, token: CancellationToken): Promise<ILanguageModelChatMetadataAndIdentifier[]>;
	$updateModelAccesslist(data: { from: ExtensionIdentifier; to: ExtensionIdentifier; enabled: boolean }[]): void;
	$startChatRequest(modelId: string, requestId: number, from: ExtensionIdentifier, messages: SerializableObjectWithBuffers<IChatMessage[]>, options: { [name: string]: any }, token: CancellationToken): Promise<void>;
	$acceptResponsePart(requestId: number, chunk: SerializableObjectWithBuffers<IChatResponsePart | IChatResponsePart[]>): Promise<void>;
	$acceptResponseDone(requestId: number, error: SerializedError | undefined): Promise<void>;
	$provideTokenLength(modelId: string, value: string | IChatMessage, token: CancellationToken): Promise<number>;
	$isFileIgnored(handle: number, uri: UriComponents, token: CancellationToken): Promise<boolean>;
}
```

**Methods:**
- `$prepareLanguageModelProvider`: Initializes language model providers
- `$updateModelAccesslist`: Updates access permissions between extensions
- `$startChatRequest`: Initiates a chat request to a language model
- `$acceptResponsePart`: Receives partial responses from model
- `$acceptResponseDone`: Handles completion or error of model response
- `$provideTokenLength`: Calculates token count for input
- `$isFileIgnored`: Checks if a file should be excluded from context

**Usage Context:** Extensions providing or consuming AI language models for code assistance, chat, etc.

### ExtHostEmbeddingsShape

Manages text embedding generation for AI features.

```typescript
export interface ExtHostEmbeddingsShape {
	$provideEmbeddings(handle: number, input: string[], token: CancellationToken): Promise<{ values: number[] }[]>;
	$acceptEmbeddingModels(models: string[]): void;
}
```

**Methods:**
- `$provideEmbeddings`: Generates vector embeddings for text inputs
- `$acceptEmbeddingModels`: Receives list of available embedding models

**Usage Context:** Extensions providing semantic search, similarity matching, or other AI features requiring text embeddings.

---

## Chat and Agents

### ExtHostChatAgentsShape2

Manages chat agents and their interactions.

```typescript
export interface ExtHostChatAgentsShape2 {
	$invokeAgent(handle: number, request: Dto<IChatAgentRequest>, context: { history: IChatAgentHistoryEntryDto[] }, token: CancellationToken): Promise<IChatAgentResult | undefined>;
	$provideFollowups(request: Dto<IChatAgentRequest>, handle: number, result: IChatAgentResult, context: { history: IChatAgentHistoryEntryDto[] }, token: CancellationToken): Promise<IChatFollowup[]>;
	$acceptFeedback(handle: number, result: IChatAgentResult, voteAction: IChatVoteAction): void;
	$acceptAction(handle: number, result: IChatAgentResult, action: IChatUserActionEvent): void;
	$invokeCompletionProvider(handle: number, query: string, token: CancellationToken): Promise<IChatAgentCompletionItem[]>;
	$provideChatTitle(handle: number, context: IChatAgentHistoryEntryDto[], token: CancellationToken): Promise<string | undefined>;
	$provideChatSummary(handle: number, context: IChatAgentHistoryEntryDto[], token: CancellationToken): Promise<string | undefined>;
	$releaseSession(sessionId: string): void;
	$detectChatParticipant(handle: number, request: Dto<IChatAgentRequest>, context: { history: IChatAgentHistoryEntryDto[] }, options: { participants: IChatParticipantMetadata[]; location: ChatAgentLocation }, token: CancellationToken): Promise<IChatParticipantDetectionResult | null | undefined>;
	$provideRelatedFiles(handle: number, request: Dto<IChatRequestDraft>, token: CancellationToken): Promise<Dto<IChatRelatedFile>[] | undefined>;
	$setRequestTools(requestId: string, tools: UserSelectedTools): void;
}
```

**Methods:**
- `$invokeAgent`: Executes a chat agent request
- `$provideFollowups`: Suggests follow-up actions after a response
- `$acceptFeedback`: Receives user feedback (thumbs up/down)
- `$acceptAction`: Handles user actions on chat responses
- `$invokeCompletionProvider`: Provides completions for chat input
- `$provideChatTitle`: Generates title for chat session
- `$provideChatSummary`: Creates summary of chat conversation
- `$releaseSession`: Cleans up chat session resources
- `$detectChatParticipant`: Determines appropriate chat participant
- `$provideRelatedFiles`: Suggests relevant files for context
- `$setRequestTools`: Configures available tools for request

**Usage Context:** Extensions implementing chat agents, AI assistants, or conversational interfaces.

### ExtHostLanguageModelToolsShape

Manages tools that can be used by language models.

```typescript
export interface ExtHostLanguageModelToolsShape {
	$onDidChangeTools(tools: IToolDataDto[]): void;
	$invokeTool(dto: IToolInvocation, token: CancellationToken): Promise<Dto<IToolResult> | SerializableObjectWithBuffers<Dto<IToolResult>>>;
	$countTokensForInvocation(callId: string, input: string, token: CancellationToken): Promise<number>;
	$prepareToolInvocation(toolId: string, context: IToolInvocationPreparationContext, token: CancellationToken): Promise<IPreparedToolInvocation | undefined>;
}
```

**Methods:**
- `$onDidChangeTools`: Notifies of available tool changes
- `$invokeTool`: Executes a tool function
- `$countTokensForInvocation`: Calculates token usage for tool calls
- `$prepareToolInvocation`: Prepares tool execution context

**Usage Context:** Extensions providing tools that language models can invoke (file operations, API calls, etc.).

### ExtHostUrlsShape

Handles external URI processing and custom protocol handling.

```typescript
export interface ExtHostUrlsShape {
	$handleExternalUri(handle: number, uri: UriComponents): Promise<void>;
}
```

**Methods:**
- `$handleExternalUri`: Processes external URIs with custom handlers

**Usage Context:** Extensions registering custom URI schemes or handling external links.

### ExtHostUriOpenersShape

Manages custom URI opening behavior.

```typescript
export interface ExtHostUriOpenersShape {
	$canOpenUri(id: string, uri: UriComponents, token: CancellationToken): Promise<languages.ExternalUriOpenerPriority>;
	$openUri(id: string, context: { resolvedUri: UriComponents; sourceUri: UriComponents }, token: CancellationToken): Promise<void>;
}
```

**Methods:**
- `$canOpenUri`: Determines if the extension can handle a URI
- `$openUri`: Opens a URI with custom handling

**Usage Context:** Extensions providing custom handling for specific URI schemes or file types.

### ExtHostChatOutputRendererShape

Handles rendering of chat output content.

```typescript
export interface ExtHostChatOutputRendererShape {
	$renderChatOutput(viewType: string, mime: string, valueData: VSBuffer, webviewHandle: string, token: CancellationToken): Promise<void>;
}
```

**Methods:**
- `$renderChatOutput`: Renders chat output content in custom format

**Usage Context:** Extensions providing custom renderers for chat responses (charts, diagrams, etc.).

### ExtHostProfileContentHandlersShape

Manages profile content import/export.

```typescript
export interface ExtHostProfileContentHandlersShape {
	$saveProfile(id: string, name: string, content: string, token: CancellationToken): Promise<UriDto<ISaveProfileResult> | null>;
	$readProfile(id: string, idOrUri: string | UriComponents, token: CancellationToken): Promise<string | null>;
}
```

**Methods:**
- `$saveProfile`: Saves profile content to storage
- `$readProfile`: Reads profile content from storage

**Usage Context:** Extensions handling user profile or settings import/export.

### ExtHostChatSessionsShape

Manages chat session providers and content.

```typescript
export interface ExtHostChatSessionsShape {
	$provideChatSessionItems(providerHandle: number, token: CancellationToken): Promise<Dto<IChatSessionItem>[]>;
	$provideChatSessionContent(providerHandle: number, sessionId: string, token: CancellationToken): Promise<ChatSessionDto>;
	$interruptChatSessionActiveResponse(providerHandle: number, sessionId: string, requestId: string): Promise<void>;
	$disposeChatSessionContent(providerHandle: number, sessionId: string): Promise<void>;
	$invokeChatSessionRequestHandler(providerHandle: number, id: string, request: IChatAgentRequest, history: any[], token: CancellationToken): Promise<IChatAgentResult>;
}
```

**Methods:**
- `$provideChatSessionItems`: Lists available chat sessions
- `$provideChatSessionContent`: Provides content for a specific session
- `$interruptChatSessionActiveResponse`: Cancels active response generation
- `$disposeChatSessionContent`: Cleans up session resources
- `$invokeChatSessionRequestHandler`: Handles chat requests within session

**Usage Context:** Extensions providing chat session management and persistence.

---

## Commands and Configuration

### ExtHostCommandsShape

Handles command execution and metadata.

```typescript
export interface ExtHostCommandsShape {
	$executeContributedCommand(id: string, ...args: any[]): Promise<unknown>;
	$getContributedCommandMetadata(): Promise<{ [id: string]: string | ICommandMetadataDto }>;
}
```

**Methods:**
- `$executeContributedCommand`: Executes a command contributed by an extension
- `$getContributedCommandMetadata`: Retrieves metadata for contributed commands

**Usage Context:** Extensions providing custom commands that can be invoked via command palette, keybindings, or API.

### ExtHostConfigurationShape

Manages configuration changes and initialization.

```typescript
export interface ExtHostConfigurationShape {
	$initializeConfiguration(data: IConfigurationInitData): void;
	$acceptConfigurationChanged(data: IConfigurationInitData, change: IConfigurationChange): void;
}
```

**Methods:**
- `$initializeConfiguration`: Initializes configuration data on startup
- `$acceptConfigurationChanged`: Handles configuration changes

**Usage Context:** Extensions that need to respond to settings changes or access configuration values.

### ExtHostDiagnosticsShape

Handles diagnostic information (errors, warnings, etc.).

```typescript
export interface ExtHostDiagnosticsShape {
	$acceptMarkersChange(data: [UriComponents, IMarkerData[]][]): void;
}
```

**Methods:**
- `$acceptMarkersChange`: Receives diagnostic marker updates

**Usage Context:** Extensions providing language servers or code analysis that produce diagnostics.

---

## Documents and Editors

### ExtHostDocumentContentProvidersShape

Provides content for virtual documents.

```typescript
export interface ExtHostDocumentContentProvidersShape {
	$provideTextDocumentContent(handle: number, uri: UriComponents): Promise<string | null | undefined>;
}
```

**Methods:**
- `$provideTextDocumentContent`: Provides content for a virtual document URI

**Usage Context:** Extensions creating virtual documents or providing content for custom schemes.

### ExtHostDocumentsShape

Manages document lifecycle and changes.

```typescript
export interface ExtHostDocumentsShape {
	$acceptModelLanguageChanged(strURL: UriComponents, newLanguageId: string): void;
	$acceptModelSaved(strURL: UriComponents): void;
	$acceptDirtyStateChanged(strURL: UriComponents, isDirty: boolean): void;
	$acceptEncodingChanged(strURL: UriComponents, encoding: string): void;
	$acceptModelChanged(strURL: UriComponents, e: ISerializedModelContentChangedEvent, isDirty: boolean): void;
}
```

**Methods:**
- `$acceptModelLanguageChanged`: Notifies of language mode changes
- `$acceptModelSaved`: Notifies when document is saved
- `$acceptDirtyStateChanged`: Notifies of dirty state changes
- `$acceptEncodingChanged`: Notifies of encoding changes
- `$acceptModelChanged`: Notifies of content changes

**Usage Context:** Extensions tracking document changes, providing language features, or managing document state.

### ExtHostDocumentSaveParticipantShape

Participates in document save operations.

```typescript
export interface ExtHostDocumentSaveParticipantShape {
	$participateInSave(resource: UriComponents, reason: SaveReason): Promise<boolean[]>;
}
```

**Methods:**
- `$participateInSave`: Allows extension to participate in save operation (e.g., format on save)

**Usage Context:** Extensions providing code formatting, linting fixes, or other save-time transformations.

### ExtHostEditorsShape

Manages text editor state and properties.

```typescript
export interface ExtHostEditorsShape {
	$acceptEditorPropertiesChanged(id: string, props: IEditorPropertiesChangeData): void;
	$acceptEditorPositionData(data: ITextEditorPositionData): void;
	$acceptEditorDiffInformation(id: string, diffInformation: ITextEditorDiffInformation[] | undefined): void;
}
```

**Methods:**
- `$acceptEditorPropertiesChanged`: Notifies of editor property changes (selections, options)
- `$acceptEditorPositionData`: Updates editor position information
- `$acceptEditorDiffInformation`: Provides diff information for editors

**Usage Context:** Extensions tracking editor state, providing editor-specific features, or managing multiple editors.

### ExtHostDocumentsAndEditorsShape

Manages the overall documents and editors state.

```typescript
export interface ExtHostDocumentsAndEditorsShape {
	$acceptDocumentsAndEditorsDelta(delta: IDocumentsAndEditorsDelta): void;
}
```

**Methods:**
- `$acceptDocumentsAndEditorsDelta`: Receives updates about document and editor additions/removals

**Usage Context:** Extensions needing to track the overall state of open documents and editors.

---

## Tree Views and Workspace

### ExtHostTreeViewsShape

Manages custom tree views in sidebars.

```typescript
export interface ExtHostTreeViewsShape {
	$getChildren(treeViewId: string, treeItemHandles?: string[]): Promise<(number | ITreeItem)[][] | undefined>;
	$handleDrop(destinationViewId: string, requestId: number, treeDataTransfer: DataTransferDTO, targetHandle: string | undefined, token: CancellationToken, operationUuid?: string, sourceViewId?: string, sourceTreeItemHandles?: string[]): Promise<void>;
	$handleDrag(sourceViewId: string, sourceTreeItemHandles: string[], operationUuid: string, token: CancellationToken): Promise<DataTransferDTO | undefined>;
	$setExpanded(treeViewId: string, treeItemHandle: string, expanded: boolean): void;
	$setSelectionAndFocus(treeViewId: string, selectionHandles: string[], focusHandle: string): void;
	$setVisible(treeViewId: string, visible: boolean): void;
	$changeCheckboxState(treeViewId: string, checkboxUpdates: CheckboxUpdate[]): void;
	$hasResolve(treeViewId: string): Promise<boolean>;
	$resolve(treeViewId: string, treeItemHandle: string, token: CancellationToken): Promise<ITreeItem | undefined>;
}
```

**Methods:**
- `$getChildren`: Provides child items for tree nodes
- `$handleDrop`: Handles drag-and-drop operations on tree items
- `$handleDrag`: Initiates drag operations from tree items
- `$setExpanded`: Notifies of expand/collapse state changes
- `$setSelectionAndFocus`: Updates selection and focus
- `$setVisible`: Notifies of visibility changes
- `$changeCheckboxState`: Handles checkbox state changes
- `$hasResolve`: Indicates if items support lazy resolution
- `$resolve`: Resolves additional properties for tree items

**Usage Context:** Extensions providing custom tree views for file explorers, project structures, or hierarchical data.

### ExtHostWorkspaceShape

Manages workspace-level operations and events.

```typescript
export interface ExtHostWorkspaceShape {
	$initializeWorkspace(workspace: IWorkspaceData | null, trusted: boolean): void;
	$acceptWorkspaceData(workspace: IWorkspaceData | null): void;
	$handleTextSearchResult(result: search.IRawFileMatch2, requestId: number): void;
	$onDidGrantWorkspaceTrust(): void;
	$getEditSessionIdentifier(folder: UriComponents, token: CancellationToken): Promise<string | undefined>;
	$provideEditSessionIdentityMatch(folder: UriComponents, identity1: string, identity2: string, token: CancellationToken): Promise<EditSessionIdentityMatch | undefined>;
	$onWillCreateEditSessionIdentity(folder: UriComponents, token: CancellationToken, timeout: number): Promise<void>;
	$provideCanonicalUri(uri: UriComponents, targetScheme: string, token: CancellationToken): Promise<UriComponents | undefined>;
}
```

**Methods:**
- `$initializeWorkspace`: Initializes workspace with trust status
- `$acceptWorkspaceData`: Updates workspace data
- `$handleTextSearchResult`: Processes search results
- `$onDidGrantWorkspaceTrust`: Notifies when workspace gains trust
- `$getEditSessionIdentifier`: Provides session identifier for sync
- `$provideEditSessionIdentityMatch`: Matches edit session identities
- `$onWillCreateEditSessionIdentity`: Prepares for session creation
- `$provideCanonicalUri`: Provides canonical URI for resources

**Usage Context:** Extensions working with workspaces, providing search capabilities, or participating in workspace trust.

---

## File System and Storage

### ExtHostFileSystemInfoShape

Provides file system capability information.

```typescript
export interface ExtHostFileSystemInfoShape {
	$acceptProviderInfos(uri: UriComponents, capabilities: number | null): void;
}
```

**Methods:**
- `$acceptProviderInfos`: Receives file system provider capability information

**Usage Context:** Extensions querying file system capabilities before performing operations.

### ExtHostFileSystemShape

Implements file system operations for custom providers.

```typescript
export interface ExtHostFileSystemShape {
	$stat(handle: number, resource: UriComponents): Promise<files.IStat>;
	$readdir(handle: number, resource: UriComponents): Promise<[string, files.FileType][]>;
	$readFile(handle: number, resource: UriComponents): Promise<VSBuffer>;
	$writeFile(handle: number, resource: UriComponents, content: VSBuffer, opts: files.IFileWriteOptions): Promise<void>;
	$rename(handle: number, resource: UriComponents, target: UriComponents, opts: files.IFileOverwriteOptions): Promise<void>;
	$copy(handle: number, resource: UriComponents, target: UriComponents, opts: files.IFileOverwriteOptions): Promise<void>;
	$mkdir(handle: number, resource: UriComponents): Promise<void>;
	$delete(handle: number, resource: UriComponents, opts: files.IFileDeleteOptions): Promise<void>;
	$watch(handle: number, session: number, resource: UriComponents, opts: files.IWatchOptions): void;
	$unwatch(handle: number, session: number): void;
	$open(handle: number, resource: UriComponents, opts: files.IFileOpenOptions): Promise<number>;
	$close(handle: number, fd: number): Promise<void>;
	$read(handle: number, fd: number, pos: number, length: number): Promise<VSBuffer>;
	$write(handle: number, fd: number, pos: number, data: VSBuffer): Promise<number>;
}
```

**Methods:**
- `$stat`: Gets file/folder statistics
- `$readdir`: Lists directory contents
- `$readFile`/`$writeFile`: File I/O operations
- `$rename`/`$copy`: File manipulation operations
- `$mkdir`/`$delete`: Directory operations
- `$watch`/`$unwatch`: File watching for changes
- `$open`/`$close`: File handle management
- `$read`/`$write`: Low-level file I/O with file descriptors

**Usage Context:** Extensions providing custom file system implementations (remote FS, virtual FS, etc.).

### ExtHostFileSystemEventServiceShape

Handles file system events and operations.

```typescript
export interface ExtHostFileSystemEventServiceShape {
	$onFileEvent(events: FileSystemEvents): void;
	$onWillRunFileOperation(operation: files.FileOperation, files: readonly SourceTargetPair[], timeout: number, token: CancellationToken): Promise<IWillRunFileOperationParticipation | undefined>;
	$onDidRunFileOperation(operation: files.FileOperation, files: readonly SourceTargetPair[]): void;
}
```

**Methods:**
- `$onFileEvent`: Receives file system change events
- `$onWillRunFileOperation`: Participates in file operations before execution
- `$onDidRunFileOperation`: Notifies after file operations complete

**Usage Context:** Extensions reacting to file changes or participating in file operations.

### ExtHostLabelServiceShape

Manages resource label formatting.

```typescript
export interface ExtHostLabelServiceShape {
	$registerResourceLabelFormatter(formatter: ResourceLabelFormatter): IDisposable;
}
```

**Methods:**
- `$registerResourceLabelFormatter`: Registers custom label formatters for resources

**Usage Context:** Extensions providing custom display names for files or resources.

### ExtHostStorageShape

Manages extension storage operations.

```typescript
export interface ExtHostStorageShape {
	$acceptValue(shared: boolean, extensionId: string, value: string): void;
}
```

**Methods:**
- `$acceptValue`: Receives storage value updates

**Usage Context:** Extensions using workspace or global storage that need to sync changes.

### ExtHostSecretStateShape

Manages secure storage for sensitive data.

```typescript
export interface ExtHostSecretStateShape {
	$onDidChangePassword(e: { extensionId: string; key: string }): Promise<void>;
}
```

**Methods:**
- `$onDidChangePassword`: Notifies when stored secrets change

**Usage Context:** Extensions storing sensitive information like API keys or tokens.

---

## Authentication and Security

### ExtHostAuthenticationShape

Manages authentication providers and sessions.

```typescript
export interface ExtHostAuthenticationShape {
	$getSessions(id: string, scopes: string[] | undefined, options: IAuthenticationGetSessionsOptions): Promise<ReadonlyArray<AuthenticationSession>>;
	$createSession(id: string, scopes: string[], options: IAuthenticationCreateSessionOptions): Promise<AuthenticationSession>;
	$getSessionsFromChallenges(id: string, constraint: AuthenticationConstraint, options: IAuthenticationGetSessionsOptions): Promise<ReadonlyArray<AuthenticationSession>>;
	$createSessionFromChallenges(id: string, constraint: AuthenticationConstraint, options: IAuthenticationCreateSessionOptions): Promise<AuthenticationSession>;
	$removeSession(id: string, sessionId: string): Promise<void>;
	$onDidChangeAuthenticationSessions(id: string, label: string, extensionIdFilter?: string[]): Promise<void>;
	$onDidUnregisterAuthenticationProvider(id: string): Promise<void>;
	$registerDynamicAuthProvider(authorizationServer: UriComponents, serverMetadata: IAuthorizationServerMetadata, resource?: IAuthorizationProtectedResourceMetadata, clientId?: string, clientSecret?: string, initialTokens?: (IAuthorizationTokenResponse & { created_at: number })[]): Promise<string>;
	$onDidChangeDynamicAuthProviderTokens(authProviderId: string, clientId: string, tokens?: (IAuthorizationTokenResponse & { created_at: number })[]): Promise<void>;
}
```

**Methods:**
- `$getSessions`: Retrieves existing authentication sessions
- `$createSession`: Creates new authentication session
- `$getSessionsFromChallenges`: Gets sessions using challenge-based auth
- `$createSessionFromChallenges`: Creates session from auth challenges
- `$removeSession`: Removes authentication session
- `$onDidChangeAuthenticationSessions`: Notifies of session changes
- `$onDidUnregisterAuthenticationProvider`: Handles provider removal
- `$registerDynamicAuthProvider`: Registers OAuth-based providers
- `$onDidChangeDynamicAuthProviderTokens`: Handles token updates

**Usage Context:** Extensions providing authentication for various services (GitHub, Azure, etc.).

### ExtHostManagedSocketsShape

Manages secure socket connections for extensions.

```typescript
export interface ExtHostManagedSocketsShape {
	$openRemoteSocket(socketFactoryId: number): Promise<number>;
	$remoteSocketWrite(socketId: number, buffer: VSBuffer): void;
	$remoteSocketEnd(socketId: number): void;
	$remoteSocketDrain(socketId: number): Promise<void>;
}
```

**Methods:**
- `$openRemoteSocket`: Opens a managed socket connection
- `$remoteSocketWrite`: Writes data to socket
- `$remoteSocketEnd`: Closes socket connection
- `$remoteSocketDrain`: Waits for socket to drain

**Usage Context:** Extensions requiring secure network communication through VS Code's managed infrastructure.

---

## Language Features

### ExtHostLanguageFeaturesShape

Provides comprehensive language feature implementations.

```typescript
export interface ExtHostLanguageFeaturesShape {
	$provideDocumentSymbols(handle: number, resource: UriComponents, token: CancellationToken): Promise<languages.DocumentSymbol[] | undefined>;
	$provideCodeLenses(handle: number, resource: UriComponents, token: CancellationToken): Promise<ICodeLensListDto | undefined>;
	$resolveCodeLens(handle: number, symbol: ICodeLensDto, token: CancellationToken): Promise<ICodeLensDto | undefined>;
	$releaseCodeLenses(handle: number, id: number): void;
	$provideDefinition(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<ILocationLinkDto[]>;
	$provideDeclaration(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<ILocationLinkDto[]>;
	$provideImplementation(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<ILocationLinkDto[]>;
	$provideTypeDefinition(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<ILocationLinkDto[]>;
	$provideHover(handle: number, resource: UriComponents, position: IPosition, context: languages.HoverContext<{ id: number }> | undefined, token: CancellationToken): Promise<HoverWithId | undefined>;
	$releaseHover(handle: number, id: number): void;
	$provideEvaluatableExpression(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.EvaluatableExpression | undefined>;
	$provideInlineValues(handle: number, resource: UriComponents, range: IRange, context: languages.InlineValueContext, token: CancellationToken): Promise<languages.InlineValue[] | undefined>;
	$provideDocumentHighlights(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.DocumentHighlight[] | undefined>;
	$provideMultiDocumentHighlights(handle: number, resource: UriComponents, position: IPosition, otherModels: UriComponents[], token: CancellationToken): Promise<Dto<languages.MultiDocumentHighlight[]> | undefined>;
	$provideLinkedEditingRanges(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<ILinkedEditingRangesDto | undefined>;
	$provideReferences(handle: number, resource: UriComponents, position: IPosition, context: languages.ReferenceContext, token: CancellationToken): Promise<ILocationDto[] | undefined>;
	$provideCodeActions(handle: number, resource: UriComponents, rangeOrSelection: IRange | ISelection, context: languages.CodeActionContext, token: CancellationToken): Promise<ICodeActionListDto | undefined>;
	$resolveCodeAction(handle: number, id: ChainedCacheId, token: CancellationToken): Promise<{ edit?: IWorkspaceEditDto; command?: ICommandDto }>;
	$releaseCodeActions(handle: number, cacheId: number): void;
	$prepareDocumentPaste(handle: number, uri: UriComponents, ranges: readonly IRange[], dataTransfer: DataTransferDTO, token: CancellationToken): Promise<DataTransferDTO | undefined>;
	$providePasteEdits(handle: number, requestId: number, uri: UriComponents, ranges: IRange[], dataTransfer: DataTransferDTO, context: IDocumentPasteContextDto, token: CancellationToken): Promise<IPasteEditDto[] | undefined>;
	$resolvePasteEdit(handle: number, id: ChainedCacheId, token: CancellationToken): Promise<{ insertText?: string; additionalEdit?: IWorkspaceEditDto }>;
	$releasePasteEdits(handle: number, cacheId: number): void;
	$provideDocumentFormattingEdits(handle: number, resource: UriComponents, options: languages.FormattingOptions, token: CancellationToken): Promise<languages.TextEdit[] | undefined>;
	$provideDocumentRangeFormattingEdits(handle: number, resource: UriComponents, range: IRange, options: languages.FormattingOptions, token: CancellationToken): Promise<languages.TextEdit[] | undefined>;
	$provideDocumentRangesFormattingEdits(handle: number, resource: UriComponents, range: IRange[], options: languages.FormattingOptions, token: CancellationToken): Promise<languages.TextEdit[] | undefined>;
	$provideOnTypeFormattingEdits(handle: number, resource: UriComponents, position: IPosition, ch: string, options: languages.FormattingOptions, token: CancellationToken): Promise<languages.TextEdit[] | undefined>;
	$provideWorkspaceSymbols(handle: number, search: string, token: CancellationToken): Promise<IWorkspaceSymbolsDto>;
	$resolveWorkspaceSymbol(handle: number, symbol: IWorkspaceSymbolDto, token: CancellationToken): Promise<IWorkspaceSymbolDto | undefined>;
	$releaseWorkspaceSymbols(handle: number, id: number): void;
	$provideRenameEdits(handle: number, resource: UriComponents, position: IPosition, newName: string, token: CancellationToken): Promise<IWorkspaceEditDto & { rejectReason?: string } | undefined>;
	$resolveRenameLocation(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.RenameLocation | undefined>;
	$supportsAutomaticNewSymbolNamesTriggerKind(handle: number): Promise<boolean | undefined>;
	$provideNewSymbolNames(handle: number, resource: UriComponents, range: IRange, triggerKind: languages.NewSymbolNameTriggerKind, token: CancellationToken): Promise<languages.NewSymbolName[] | undefined>;
	$provideDocumentSemanticTokens(handle: number, resource: UriComponents, previousResultId: number, token: CancellationToken): Promise<VSBuffer | null>;
	$releaseDocumentSemanticTokens(handle: number, semanticColoringResultId: number): void;
	$provideDocumentRangeSemanticTokens(handle: number, resource: UriComponents, range: IRange, token: CancellationToken): Promise<VSBuffer | null>;
	$provideCompletionItems(handle: number, resource: UriComponents, position: IPosition, context: languages.CompletionContext, token: CancellationToken): Promise<ISuggestResultDto | undefined>;
	$resolveCompletionItem(handle: number, id: ChainedCacheId, token: CancellationToken): Promise<ISuggestDataDto | undefined>;
	$releaseCompletionItems(handle: number, id: number): void;
	$provideInlineCompletions(handle: number, resource: UriComponents, position: IPosition, context: languages.InlineCompletionContext, token: CancellationToken): Promise<IdentifiableInlineCompletions | undefined>;
	$handleInlineCompletionDidShow(handle: number, pid: number, idx: number, updatedInsertText: string): void;
	$handleInlineCompletionPartialAccept(handle: number, pid: number, idx: number, acceptedCharacters: number, info: languages.PartialAcceptInfo): void;
	$handleInlineCompletionEndOfLifetime(handle: number, pid: number, idx: number, reason: languages.InlineCompletionEndOfLifeReason<{ pid: number; idx: number }>): void;
	$handleInlineCompletionRejection(handle: number, pid: number, idx: number): void;
	$freeInlineCompletionsList(handle: number, pid: number, reason: languages.InlineCompletionsDisposeReason): void;
	$provideSignatureHelp(handle: number, resource: UriComponents, position: IPosition, context: languages.SignatureHelpContext, token: CancellationToken): Promise<ISignatureHelpDto | undefined>;
	$releaseSignatureHelp(handle: number, id: number): void;
	$provideInlayHints(handle: number, resource: UriComponents, range: IRange, token: CancellationToken): Promise<IInlayHintsDto | undefined>;
	$resolveInlayHint(handle: number, id: ChainedCacheId, token: CancellationToken): Promise<IInlayHintDto | undefined>;
	$releaseInlayHints(handle: number, id: number): void;
	$provideDocumentLinks(handle: number, resource: UriComponents, token: CancellationToken): Promise<ILinksListDto | undefined>;
	$resolveDocumentLink(handle: number, id: ChainedCacheId, token: CancellationToken): Promise<ILinkDto | undefined>;
	$releaseDocumentLinks(handle: number, id: number): void;
	$provideDocumentColors(handle: number, resource: UriComponents, token: CancellationToken): Promise<IRawColorInfo[]>;
	$provideColorPresentations(handle: number, resource: UriComponents, colorInfo: IRawColorInfo, token: CancellationToken): Promise<languages.IColorPresentation[] | undefined>;
	$provideFoldingRanges(handle: number, resource: UriComponents, context: languages.FoldingContext, token: CancellationToken): Promise<languages.FoldingRange[] | undefined>;
	$provideSelectionRanges(handle: number, resource: UriComponents, positions: IPosition[], token: CancellationToken): Promise<languages.SelectionRange[][]>;
	$prepareCallHierarchy(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<ICallHierarchyItemDto[] | undefined>;
	$provideCallHierarchyIncomingCalls(handle: number, sessionId: string, itemId: string, token: CancellationToken): Promise<IIncomingCallDto[] | undefined>;
	$provideCallHierarchyOutgoingCalls(handle: number, sessionId: string, itemId: string, token: CancellationToken): Promise<IOutgoingCallDto[] | undefined>;
	$releaseCallHierarchy(handle: number, sessionId: string): void;
	$setWordDefinitions(wordDefinitions: ILanguageWordDefinitionDto[]): void;
	$prepareTypeHierarchy(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<ITypeHierarchyItemDto[] | undefined>;
	$provideTypeHierarchySupertypes(handle: number, sessionId: string, itemId: string, token: CancellationToken): Promise<ITypeHierarchyItemDto[] | undefined>;
	$provideTypeHierarchySubtypes(handle: number, sessionId: string, itemId: string, token: CancellationToken): Promise<ITypeHierarchyItemDto[] | undefined>;
	$releaseTypeHierarchy(handle: number, sessionId: string): void;
	$provideDocumentOnDropEdits(handle: number, requestId: number, resource: UriComponents, position: IPosition, dataTransferDto: DataTransferDTO, token: CancellationToken): Promise<IDocumentDropEditDto[] | undefined>;
	$releaseDocumentOnDropEdits(handle: number, cacheId: number): void;
}
```

This extensive interface covers all major language features including:
- **Navigation**: Go to definition, declaration, implementation, type definition
- **Symbols**: Document and workspace symbols
- **Code Intelligence**: Hover, references, highlights, code lenses
- **Code Actions**: Quick fixes, refactorings, code actions
- **Formatting**: Document, range, and on-type formatting
- **Completion**: Auto-completion and inline completions
- **Semantic Analysis**: Semantic tokens, inlay hints
- **Editing**: Rename, linked editing ranges, paste edits
- **Hierarchies**: Call and type hierarchies
- **Visual Features**: Folding ranges, selection ranges, colors
- **Advanced Features**: Document links, drop edits

**Usage Context:** Language servers and extensions providing comprehensive language support.

### ExtHostLanguagesShape

Manages language identification and registration.

```typescript
export interface ExtHostLanguagesShape {
	$acceptLanguageIds(ids: string[]): void;
}
```

**Methods:**
- `$acceptLanguageIds`: Receives list of registered language identifiers

**Usage Context:** Extensions working with multiple languages or registering new language modes.

### ExtHostHeapServiceShape

Manages memory and garbage collection events.

```typescript
export interface ExtHostHeapServiceShape {
	$onGarbageCollection(ids: number[]): void;
}
```

**Methods:**
- `$onGarbageCollection`: Notifies when objects are garbage collected

**Usage Context:** Extensions managing object lifecycles or memory-sensitive operations.

---

## Quick Open and Telemetry

### ExtHostQuickOpenShape

Manages quick pick and input box interactions.

```typescript
export interface ExtHostQuickOpenShape {
	$onItemSelected(handle: number): void;
	$validateInput(input: string): Promise<string | { content: string; severity: Severity } | null | undefined>;
	$onDidChangeActive(sessionId: number, handles: number[]): void;
	$onDidChangeSelection(sessionId: number, handles: number[]): void;
	$onDidAccept(sessionId: number): void;
	$onDidChangeValue(sessionId: number, value: string): void;
	$onDidTriggerButton(sessionId: number, handle: number): void;
	$onDidTriggerItemButton(sessionId: number, itemHandle: number, buttonHandle: number): void;
	$onDidHide(sessionId: number): void;
}
```

**Methods:**
- `$onItemSelected`: Handles item selection in quick pick
- `$validateInput`: Validates input box text
- `$onDidChangeActive`: Notifies of active item changes
- `$onDidChangeSelection`: Notifies of selection changes
- `$onDidAccept`: Handles acceptance of selection
- `$onDidChangeValue`: Handles input value changes
- `$onDidTriggerButton`: Handles button activation
- `$onDidTriggerItemButton`: Handles item-specific button activation
- `$onDidHide`: Notifies when quick pick is hidden

**Usage Context:** Extensions providing interactive selection or input interfaces.

### ExtHostTelemetryShape

Manages telemetry collection and privacy settings.

```typescript
export interface ExtHostTelemetryShape {
	$initializeTelemetryLevel(level: TelemetryLevel, supportsTelemetry: boolean, productConfig?: { usage: boolean; error: boolean }): void;
	$onDidChangeTelemetryLevel(level: TelemetryLevel): void;
}
```

**Methods:**
- `$initializeTelemetryLevel`: Initializes telemetry configuration
- `$onDidChangeTelemetryLevel`: Notifies of telemetry level changes

**Usage Context:** Extensions that collect telemetry data respecting user privacy preferences.

---

## Terminal

### ExtHostTerminalServiceShape

Manages terminal lifecycle and interactions.

```typescript
export interface ExtHostTerminalServiceShape {
	$acceptTerminalClosed(id: number, exitCode: number | undefined, exitReason: TerminalExitReason): void;
	$acceptTerminalOpened(id: number, extHostTerminalId: string | undefined, name: string, shellLaunchConfig: IShellLaunchConfigDto): void;
	$acceptActiveTerminalChanged(id: number | null): void;
	$acceptTerminalProcessId(id: number, processId: number): void;
	$acceptTerminalProcessData(id: number, data: string): void;
	$acceptDidExecuteCommand(id: number, command: ITerminalCommandDto): void;
	$acceptTerminalTitleChange(id: number, name: string): void;
	$acceptTerminalDimensions(id: number, cols: number, rows: number): void;
	$acceptTerminalMaximumDimensions(id: number, cols: number, rows: number): void;
	$acceptTerminalInteraction(id: number): void;
	$acceptTerminalSelection(id: number, selection: string | undefined): void;
	$acceptTerminalShellType(id: number, shellType: TerminalShellType | undefined): void;
	$startExtensionTerminal(id: number, initialDimensions: ITerminalDimensionsDto | undefined): Promise<ITerminalLaunchError | undefined>;
	$acceptProcessAckDataEvent(id: number, charCount: number): void;
	$acceptProcessInput(id: number, data: string): void;
	$acceptProcessResize(id: number, cols: number, rows: number): void;
	$acceptProcessShutdown(id: number, immediate: boolean): void;
	$acceptProcessRequestInitialCwd(id: number): void;
	$acceptProcessRequestCwd(id: number): void;
	$acceptProcessRequestLatency(id: number): Promise<number>;
	$provideLinks(id: number, line: string): Promise<ITerminalLinkDto[]>;
	$activateLink(id: number, linkId: number): void;
	$initEnvironmentVariableCollections(collections: [string, ISerializableEnvironmentVariableCollection][]): void;
	$acceptDefaultProfile(profile: ITerminalProfile, automationProfile: ITerminalProfile): void;
	$createContributedProfileTerminal(id: string, options: ICreateContributedTerminalProfileOptions): Promise<void>;
	$provideTerminalQuickFixes(id: string, matchResult: TerminalCommandMatchResultDto, token: CancellationToken): Promise<SingleOrMany<TerminalQuickFix> | undefined>;
	$provideTerminalCompletions(id: string, options: ITerminalCompletionContextDto, token: CancellationToken): Promise<TerminalCompletionListDto | undefined>;
}
```

**Methods:**
- **Lifecycle Events**: Terminal creation, closure, activation changes
- **Process Management**: Process data, input, resize, shutdown
- **Interaction**: Selection, shell type, dimensions tracking
- **Features**: Link detection, quick fixes, completions
- **Configuration**: Environment variables, profiles, shell launch config

**Usage Context:** Extensions creating terminals, providing terminal features, or integrating with terminal processes.

### ExtHostTerminalShellIntegrationShape

Manages shell integration features for enhanced terminal functionality.

```typescript
export interface ExtHostTerminalShellIntegrationShape {
	$shellIntegrationChange(instanceId: number): void;
	$shellExecutionStart(instanceId: number, commandLineValue: string, commandLineConfidence: TerminalShellExecutionCommandLineConfidence, isTrusted: boolean, cwd: string | undefined): void;
	$shellExecutionEnd(instanceId: number, commandLineValue: string, commandLineConfidence: TerminalShellExecutionCommandLineConfidence, isTrusted: boolean, exitCode: number | undefined): void;
	$shellExecutionData(instanceId: number, data: string): void;
	$shellEnvChange(instanceId: number, shellEnvKeys: string[], shellEnvValues: string[], isTrusted: boolean): void;
	$cwdChange(instanceId: number, cwd: string | undefined): void;
	$closeTerminal(instanceId: number): void;
}
```

**Methods:**
- `$shellIntegrationChange`: Notifies of shell integration state changes
- `$shellExecutionStart`/`$shellExecutionEnd`: Track command execution lifecycle
- `$shellExecutionData`: Receives command output data
- `$shellEnvChange`: Notifies of environment variable changes
- `$cwdChange`: Tracks working directory changes
- `$closeTerminal`: Handles terminal closure

**Usage Context:** Extensions leveraging shell integration for command tracking, environment monitoring, or enhanced terminal features.

---

## Source Control

### ExtHostSCMShape

Manages Source Control Management providers and operations.

```typescript
export interface ExtHostSCMShape {
	$provideOriginalResource(sourceControlHandle: number, uri: UriComponents, token: CancellationToken): Promise<UriComponents | null>;
	$provideSecondaryOriginalResource(sourceControlHandle: number, uri: UriComponents, token: CancellationToken): Promise<UriComponents | null>;
	$onInputBoxValueChange(sourceControlHandle: number, value: string): void;
	$executeResourceCommand(sourceControlHandle: number, groupHandle: number, handle: number, preserveFocus: boolean): Promise<void>;
	$validateInput(sourceControlHandle: number, value: string, cursorPosition: number): Promise<[string | IMarkdownString, number] | undefined>;
	$setSelectedSourceControl(selectedSourceControlHandle: number | undefined): Promise<void>;
	$provideHistoryItemRefs(sourceControlHandle: number, historyItemRefs: string[] | undefined, token: CancellationToken): Promise<SCMHistoryItemRefDto[] | undefined>;
	$provideHistoryItems(sourceControlHandle: number, options: ISCMHistoryOptions, token: CancellationToken): Promise<SCMHistoryItemDto[] | undefined>;
	$provideHistoryItemChanges(sourceControlHandle: number, historyItemId: string, historyItemParentId: string | undefined, token: CancellationToken): Promise<SCMHistoryItemChangeDto[] | undefined>;
	$resolveHistoryItemChatContext(sourceControlHandle: number, historyItemId: string, token: CancellationToken): Promise<string | undefined>;
	$resolveHistoryItemRefsCommonAncestor(sourceControlHandle: number, historyItemRefs: string[], token: CancellationToken): Promise<string | undefined>;
}
```

**Methods:**
- `$provideOriginalResource`: Provides original version of changed files
- `$provideSecondaryOriginalResource`: Provides secondary comparison version
- `$onInputBoxValueChange`: Handles commit message input changes
- `$executeResourceCommand`: Executes commands on SCM resources
- `$validateInput`: Validates commit message input
- `$setSelectedSourceControl`: Sets active SCM provider
- `$provideHistoryItemRefs`: Provides branch/tag references
- `$provideHistoryItems`: Provides commit history
- `$provideHistoryItemChanges`: Provides file changes for commits
- `$resolveHistoryItemChatContext`: Provides context for AI chat
- `$resolveHistoryItemRefsCommonAncestor`: Finds common ancestor

**Usage Context:** Extensions implementing source control providers (Git, SVN, etc.).

### ExtHostQuickDiffShape

Provides quick diff functionality for source control.

```typescript
export interface ExtHostQuickDiffShape {
	$provideOriginalResource(sourceControlHandle: number, uri: UriComponents, token: CancellationToken): Promise<UriComponents | null>;
}
```

**Methods:**
- `$provideOriginalResource`: Provides original version for diff gutter

**Usage Context:** Extensions providing quick diff indicators in editor gutter.

### ExtHostShareShape

Manages resource sharing capabilities.

```typescript
export interface ExtHostShareShape {
	$provideShare(handle: number, shareableItem: IShareableItemDto, token: CancellationToken): Promise<UriComponents | string | undefined>;
}
```

**Methods:**
- `$provideShare`: Generates shareable links for resources

**Usage Context:** Extensions providing sharing capabilities for files, selections, or other resources.

---

## Tasks and Debugging

### ExtHostTaskShape

Manages task execution and configuration.

```typescript
export interface ExtHostTaskShape {
	$provideTasks(handle: number, validTypes: { [key: string]: boolean }): Promise<tasks.ITaskSetDTO>;
	$resolveTask(handle: number, taskDTO: tasks.ITaskDTO): Promise<tasks.ITaskDTO | undefined>;
	$onDidStartTask(execution: tasks.ITaskExecutionDTO, terminalId: number, resolvedDefinition: tasks.ITaskDefinitionDTO): void;
	$onDidStartTaskProcess(value: tasks.ITaskProcessStartedDTO): void;
	$onDidEndTaskProcess(value: tasks.ITaskProcessEndedDTO): void;
	$OnDidEndTask(execution: tasks.ITaskExecutionDTO): void;
	$onDidStartTaskProblemMatchers(status: tasks.ITaskProblemMatcherStartedDto): void;
	$onDidEndTaskProblemMatchers(status: tasks.ITaskProblemMatcherEndedDto): void;
	$resolveVariables(workspaceFolder: UriComponents, toResolve: { process?: { name: string; cwd?: string }; variables: string[] }): Promise<{ process?: string; variables: { [key: string]: string } }>;
	$jsonTasksSupported(): Promise<boolean>;
	$findExecutable(command: string, cwd?: string, paths?: string[]): Promise<string | undefined>;
}
```

**Methods:**
- `$provideTasks`: Provides available tasks for task type
- `$resolveTask`: Resolves task configuration details
- Task lifecycle events: start, process start/end, task end
- `$onDidStartTaskProblemMatchers`/`$onDidEndTaskProblemMatchers`: Problem matcher events
- `$resolveVariables`: Resolves task variables
- `$jsonTasksSupported`: Indicates JSON task support
- `$findExecutable`: Locates executable files

**Usage Context:** Extensions providing task types, build systems, or custom tooling integration.

### ExtHostDebugServiceShape

Manages debugging sessions and configuration.

```typescript
export interface ExtHostDebugServiceShape {
	$substituteVariables(folder: UriComponents | undefined, config: IConfig): Promise<IConfig>;
	$runInTerminal(args: DebugProtocol.RunInTerminalRequestArguments, sessionId: string): Promise<number | undefined>;
	$startDASession(handle: number, session: IDebugSessionDto): Promise<void>;
	$stopDASession(handle: number): Promise<void>;
	$sendDAMessage(handle: number, message: DebugProtocol.ProtocolMessage): void;
	$resolveDebugConfiguration(handle: number, folder: UriComponents | undefined, debugConfiguration: IConfig, token: CancellationToken): Promise<IConfig | null | undefined>;
	$resolveDebugConfigurationWithSubstitutedVariables(handle: number, folder: UriComponents | undefined, debugConfiguration: IConfig, token: CancellationToken): Promise<IConfig | null | undefined>;
	$provideDebugConfigurations(handle: number, folder: UriComponents | undefined, token: CancellationToken): Promise<IConfig[]>;
	$provideDebugAdapter(handle: number, session: IDebugSessionDto): Promise<Dto<IAdapterDescriptor>>;
	$acceptDebugSessionStarted(session: IDebugSessionDto): void;
	$acceptDebugSessionTerminated(session: IDebugSessionDto): void;
	$acceptDebugSessionActiveChanged(session: IDebugSessionDto | undefined): void;
	$acceptDebugSessionCustomEvent(session: IDebugSessionDto, event: any): void;
	$acceptBreakpointsDelta(delta: IBreakpointsDeltaDto): void;
	$acceptDebugSessionNameChanged(session: IDebugSessionDto, name: string): void;
	$acceptStackFrameFocus(focus: IThreadFocusDto | IStackFrameFocusDto | undefined): void;
	$provideDebugVisualizers(extensionId: string, id: string, context: IDebugVisualizationContext, token: CancellationToken): Promise<IDebugVisualization.Serialized[]>;
	$resolveDebugVisualizer(id: number, token: CancellationToken): Promise<MainThreadDebugVisualization>;
	$executeDebugVisualizerCommand(id: number): Promise<void>;
	$disposeDebugVisualizers(ids: number[]): void;
	$getVisualizerTreeItem(treeId: string, element: IDebugVisualizationContext): Promise<IDebugVisualizationTreeItem.Serialized | undefined>;
	$getVisualizerTreeItemChildren(treeId: string, element: number): Promise<IDebugVisualizationTreeItem.Serialized[]>;
	$editVisualizerTreeItem(element: number, value: string): Promise<IDebugVisualizationTreeItem.Serialized | undefined>;
	$disposeVisualizedTree(element: number): void;
}
```

**Methods:**
- **Configuration**: Variable substitution, configuration resolution, adapter provision
- **Session Management**: Debug session lifecycle events
- **Debug Adapter Protocol**: Message communication with debug adapters
- **Visualization**: Debug visualizers for complex data structures
- **Breakpoints**: Breakpoint change notifications
- **UI Integration**: Terminal execution, stack frame focus

**Usage Context:** Extensions providing debug adapters, language debuggers, or custom debug visualizations.

---

## Notebook Support

### ExtHostNotebookShape

Comprehensive notebook functionality including serialization and search.

```typescript
export interface ExtHostNotebookShape extends ExtHostNotebookDocumentsAndEditorsShape {
	$provideNotebookCellStatusBarItems(handle: number, uri: UriComponents, index: number, token: CancellationToken): Promise<INotebookCellStatusBarListDto | undefined>;
	$releaseNotebookCellStatusBarItems(id: number): void;
	
	$dataToNotebook(handle: number, data: VSBuffer, token: CancellationToken): Promise<SerializableObjectWithBuffers<NotebookDataDto>>;
	$notebookToData(handle: number, data: SerializableObjectWithBuffers<NotebookDataDto>, token: CancellationToken): Promise<VSBuffer>;
	$saveNotebook(handle: number, uri: UriComponents, versionId: number, options: files.IWriteFileOptions, token: CancellationToken): Promise<INotebookPartialFileStatsWithMetadata | files.FileOperationError>;
	
	$searchInNotebooks(handle: number, textQuery: search.ITextQuery, viewTypeFileTargets: NotebookPriorityInfo[], otherViewTypeFileTargets: NotebookPriorityInfo[], token: CancellationToken): Promise<{ results: IRawClosedNotebookFileMatch[]; limitHit: boolean }>;
}
```

**Methods:**
- `$provideNotebookCellStatusBarItems`: Provides status bar items for cells
- `$dataToNotebook`/`$notebookToData`: Serialization/deserialization
- `$saveNotebook`: Saves notebook to storage
- `$searchInNotebooks`: Searches within notebook content

**Usage Context:** Extensions providing notebook serializers, custom notebook types, or notebook-related features.

### ExtHostNotebookDocumentSaveParticipantShape

Participates in notebook save operations.

```typescript
export interface ExtHostNotebookDocumentSaveParticipantShape {
	$participateInSave(resource: UriComponents, reason: SaveReason, token: CancellationToken): Promise<boolean>;
}
```

**Methods:**
- `$participateInSave`: Allows extension to participate in notebook save

**Usage Context:** Extensions providing notebook formatting, cleanup, or validation on save.

### ExtHostNotebookRenderersShape

Manages notebook output renderers.

```typescript
export interface ExtHostNotebookRenderersShape {
	$postRendererMessage(editorId: string, rendererId: string, message: unknown): void;
}
```

**Methods:**
- `$postRendererMessage`: Sends messages to notebook output renderers

**Usage Context:** Extensions providing custom notebook output renderers.

### ExtHostNotebookDocumentsAndEditorsShape

Manages notebook document and editor lifecycle.

```typescript
export interface ExtHostNotebookDocumentsAndEditorsShape {
	$acceptDocumentAndEditorsDelta(delta: SerializableObjectWithBuffers<INotebookDocumentsAndEditorsDelta>): void;
}
```

**Methods:**
- `$acceptDocumentAndEditorsDelta`: Receives notebook document/editor changes

**Usage Context:** Extensions tracking notebook document and editor state.

### ExtHostNotebookDocumentsShape

Manages notebook document content changes.

```typescript
export interface ExtHostNotebookDocumentsShape {
	$acceptModelChanged(uriComponents: UriComponents, event: SerializableObjectWithBuffers<NotebookCellsChangedEventDto>, isDirty: boolean, newMetadata?: notebookCommon.NotebookDocumentMetadata): void;
	$acceptDirtyStateChanged(uriComponents: UriComponents, isDirty: boolean): void;
	$acceptModelSaved(uriComponents: UriComponents): void;
}
```

**Methods:**
- `$acceptModelChanged`: Receives content change events
- `$acceptDirtyStateChanged`: Receives dirty state changes
- `$acceptModelSaved`: Notifies when notebook is saved

**Usage Context:** Extensions reacting to notebook content changes.

### ExtHostNotebookEditorsShape

Manages notebook editor properties and view state.

```typescript
export interface ExtHostNotebookEditorsShape {
	$acceptEditorPropertiesChanged(id: string, data: INotebookEditorPropertiesChangeData): void;
	$acceptEditorViewColumns(data: INotebookEditorViewColumnInfo): void;
}
```

**Methods:**
- `$acceptEditorPropertiesChanged`: Receives editor property changes
- `$acceptEditorViewColumns`: Receives view column information

**Usage Context:** Extensions tracking notebook editor state and layout.

### ExtHostNotebookKernelsShape

Manages notebook kernel operations and communication.

```typescript
export interface ExtHostNotebookKernelsShape {
	$acceptNotebookAssociation(handle: number, uri: UriComponents, value: boolean): void;
	$executeCells(handle: number, uri: UriComponents, handles: number[]): Promise<void>;
	$cancelCells(handle: number, uri: UriComponents, handles: number[]): Promise<void>;
	$acceptKernelMessageFromRenderer(handle: number, editorId: string, message: any): void;
	$provideKernelSourceActions(handle: number, token: CancellationToken): Promise<notebookCommon.INotebookKernelSourceAction[]>;
	$provideVariables(handle: number, requestId: string, notebookUri: UriComponents, parentId: number | undefined, kind: 'named' | 'indexed', start: number, token: CancellationToken): Promise<void>;
}
```

**Methods:**
- `$acceptNotebookAssociation`: Handles kernel-notebook associations
- `$executeCells`/`$cancelCells`: Cell execution control
- `$acceptKernelMessageFromRenderer`: Receives messages from renderers
- `$provideKernelSourceActions`: Provides kernel-specific actions
- `$provideVariables`: Provides variable inspection data

**Usage Context:** Extensions implementing notebook kernels or kernel-related features.

### ExtHostInteractiveShape

Manages interactive window documents.

```typescript
export interface ExtHostInteractiveShape {
	$willAddInteractiveDocument(uri: UriComponents, eol: string, languageId: string, notebookUri: UriComponents): void;
	$willRemoveInteractiveDocument(uri: UriComponents, notebookUri: UriComponents): void;
}
```

**Methods:**
- `$willAddInteractiveDocument`: Notifies of interactive document addition
- `$willRemoveInteractiveDocument`: Notifies of interactive document removal

**Usage Context:** Extensions working with interactive windows (REPL-like interfaces).

---

## Testing

### ExtHostTestingShape

Comprehensive testing framework integration.

```typescript
export interface ExtHostTestingShape {
	$runControllerTests(req: IStartControllerTests[], token: CancellationToken): Promise<{ error?: string }[]>;
	$startContinuousRun(req: ICallProfileRunHandler[], token: CancellationToken): Promise<{ error?: string }[]>;
	$cancelExtensionTestRun(runId: string | undefined, taskId: string | undefined): void;
	$acceptDiff(diff: TestsDiffOp.Serialized[]): void;
	$expandTest(testId: string, levels: number): Promise<void>;
	$getCoverageDetails(coverageId: string, testId: string | undefined, token: CancellationToken): Promise<CoverageDetails.Serialized[]>;
	$disposeRun(runId: string): void;
	$configureRunProfile(controllerId: string, configId: number): void;
	$refreshTests(controllerId: string, token: CancellationToken): Promise<void>;
	$syncTests(): Promise<void>;
	$setDefaultRunProfiles(profiles: Record<string, number[]>): void;
	$getTestsRelatedToCode(uri: UriComponents, position: IPosition, token: CancellationToken): Promise<string[]>;
	$getCodeRelatedToTest(testId: string, token: CancellationToken): Promise<ILocationDto[]>;
	
	$publishTestResults(results: ISerializedTestResults[]): void;
	$provideTestFollowups(req: TestMessageFollowupRequest, token: CancellationToken): Promise<TestMessageFollowupResponse[]>;
	$executeTestFollowup(id: number): Promise<void>;
	$disposeTestFollowups(id: number[]): void;
}
```

**Methods:**
- **Test Execution**: Run tests, continuous testing, cancellation
- **Test Discovery**: Test diff handling, expansion, refresh
- **Coverage**: Coverage details and reporting
- **Configuration**: Run profiles, test relationship mapping
- **Results**: Test result publishing and follow-up actions

**Usage Context:** Extensions providing test frameworks, test runners, or testing tools.

---

## Tunneling and Network

### ExtHostTunnelServiceShape

Manages port forwarding and tunnel operations.

```typescript
export interface ExtHostTunnelServiceShape {
	$forwardPort(tunnelOptions: TunnelOptions, tunnelCreationOptions: TunnelCreationOptions): Promise<TunnelDto | string | undefined>;
	$closeTunnel(remote: { host: string; port: number }, silent?: boolean): Promise<void>;
	$onDidTunnelsChange(): Promise<void>;
	$registerCandidateFinder(enable: boolean): Promise<void>;
	$applyCandidateFilter(candidates: CandidatePort[]): Promise<CandidatePort[]>;
	$providePortAttributes(handles: number[], ports: number[], pid: number | undefined, commandline: string | undefined, cancellationToken: CancellationToken): Promise<ProvidedPortAttributes[]>;
}
```

**Methods:**
- `$forwardPort`: Creates port forwarding tunnels
- `$closeTunnel`: Closes existing tunnels
- `$onDidTunnelsChange`: Notifies of tunnel changes
- `$registerCandidateFinder`: Registers port detection
- `$applyCandidateFilter`: Filters detected ports
- `$providePortAttributes`: Provides port metadata

**Usage Context:** Extensions working with remote development, port forwarding, or network services.

---

## Theming and Localization

### ExtHostThemingShape

Manages theme changes and theming support.

```typescript
export interface ExtHostThemingShape {
	$onColorThemeChange(themeType: string): void;
}
```

**Methods:**
- `$onColorThemeChange`: Notifies of color theme changes

**Usage Context:** Extensions that need to adapt to theme changes or provide theme-aware functionality.

### ExtHostLocalizationShape

Manages localization and internationalization.

```typescript
export interface ExtHostLocalizationShape {
	getMessage(extensionId: string, details: IStringDetails): string;
	getBundle(extensionId: string): { [key: string]: string } | undefined;
	getBundleUri(extensionId: string): URI | undefined;
	initializeLocalizedMessages(extension: IExtensionDescription): Promise<void>;
}
```

**Methods:**
- `getMessage`: Retrieves localized messages
- `getBundle`: Gets complete localization bundle
- `getBundleUri`: Gets bundle resource URI
- `initializeLocalizedMessages`: Initializes localization for extension

**Usage Context:** Extensions supporting multiple languages or requiring localized content.

---

## Data Channels and MCP

### ExtHostDataChannelsShape

Manages data channel communication.

```typescript
export interface ExtHostDataChannelsShape {
	$onDidReceiveData(channelId: string, data: unknown): void;
}
```

**Methods:**
- `$onDidReceiveData`: Receives data from data channels

**Usage Context:** Extensions using data channels for communication with external systems.

### ExtHostMcpShape

Manages Model Context Protocol (MCP) integration.

```typescript
export interface ExtHostMcpShape {
	$resolveMcpLaunch(collectionId: string, label: string): Promise<McpServerLaunch.Serialized | undefined>;
	$startMcp(id: number, launch: McpServerLaunch.Serialized): void;
	$stopMcp(id: number): void;
	$sendMessage(id: number, message: string): void;
	$waitForInitialCollectionProviders(): Promise<void>;
}
```

**Methods:**
- `$resolveMcpLaunch`: Resolves MCP server launch configuration
- `$startMcp`/`$stopMcp`: MCP server lifecycle management
- `$sendMessage`: Sends messages to MCP servers
- `$waitForInitialCollectionProviders`: Waits for provider initialization

**Usage Context:** Extensions integrating with MCP servers for AI model context and tooling.

---

## Additional Interfaces

### ExtHostWindowShape

Manages window state and focus events.

```typescript
export interface ExtHostWindowShape {
	$onDidChangeWindowFocus(value: boolean): void;
	$onDidChangeWindowActive(value: boolean): void;
	$onDidChangeActiveNativeWindowHandle(handle: string | undefined): void;
}
```

**Methods:**
- `$onDidChangeWindowFocus`: Notifies of window focus changes
- `$onDidChangeWindowActive`: Notifies of window active state changes
- `$onDidChangeActiveNativeWindowHandle`: Notifies of native window handle changes

**Usage Context:** Extensions reacting to window state changes.

### ExtHostLogLevelServiceShape

Manages logging level configuration.

```typescript
export interface ExtHostLogLevelServiceShape {
	$setLogLevel(level: LogLevel, resource?: UriComponents): void;
}
```

**Methods:**
- `$setLogLevel`: Sets logging level for extension or resource

**Usage Context:** Extensions with configurable logging levels.

### ExtHostOutputServiceShape

Manages output channel visibility.

```typescript
export interface ExtHostOutputServiceShape {
	$setVisibleChannel(channelId: string | null): void;
}
```

**Methods:**
- `$setVisibleChannel`: Sets the visible output channel

**Usage Context:** Extensions managing output channel visibility.

### ExtHostProgressShape

Manages progress notification cancellation.

```typescript
export interface ExtHostProgressShape {
	$acceptProgressCanceled(handle: number): void;
}
```

**Methods:**
- `$acceptProgressCanceled`: Notifies when progress is canceled

**Usage Context:** Extensions showing cancellable progress operations.

### ExtHostCommentsShape

Manages comment threading and review functionality.

```typescript
export interface ExtHostCommentsShape {
	$createCommentThreadTemplate(commentControllerHandle: number, uriComponents: UriComponents, range: IRange | undefined, editorId?: string): Promise<void>;
	$updateCommentThreadTemplate(commentControllerHandle: number, threadHandle: number, range: IRange): Promise<void>;
	$updateCommentThread(commentControllerHandle: number, threadHandle: number, changes: CommentThreadChanges): Promise<void>;
	$deleteCommentThread(commentControllerHandle: number, commentThreadHandle: number): void;
	$provideCommentingRanges(commentControllerHandle: number, uriComponents: UriComponents, token: CancellationToken): Promise<{ ranges: IRange[]; fileComments: boolean } | undefined>;
	$toggleReaction(commentControllerHandle: number, threadHandle: number, uri: UriComponents, comment: languages.Comment, reaction: languages.CommentReaction): Promise<void>;
	$setActiveComment(controllerHandle: number, commentInfo: { commentThreadHandle: number; uniqueIdInThread?: number } | undefined): Promise<void>;
}
```

**Methods:**
- Comment thread management: creation, updates, deletion
- `$provideCommentingRanges`: Provides commentable ranges
- `$toggleReaction`: Handles comment reactions
- `$setActiveComment`: Sets active comment context

**Usage Context:** Extensions providing code review, commenting, or collaboration features.

### ExtHostDecorationsShape

Provides file and folder decorations.

```typescript
export interface ExtHostDecorationsShape {
	$provideDecorations(handle: number, requests: DecorationRequest[], token: CancellationToken): Promise<DecorationReply>;
}
```

**Methods:**
- `$provideDecorations`: Provides decorations for file explorer items

**Usage Context:** Extensions adding visual indicators to files and folders (badges, colors, etc.).

### ExtHostTimelineShape

Provides timeline information for resources.

```typescript
export interface ExtHostTimelineShape {
	$getTimeline(source: string, uri: UriComponents, options: TimelineOptions, token: CancellationToken): Promise<Dto<Timeline> | undefined>;
}
```

**Methods:**
- `$getTimeline`: Provides timeline information for resources

**Usage Context:** Extensions showing historical information or version timelines.

### ExtHostSearchShape

Manages custom search providers.

```typescript
export interface ExtHostSearchShape {
	$enableExtensionHostSearch(): void;
	$getAIName(handle: number): Promise<string | undefined>;
	$provideFileSearchResults(handle: number, session: number, query: search.IRawQuery, token: CancellationToken): Promise<search.ISearchCompleteStats>;
	$provideAITextSearchResults(handle: number, session: number, query: search.IRawAITextQuery, token: CancellationToken): Promise<search.ISearchCompleteStats>;
	$provideTextSearchResults(handle: number, session: number, query: search.IRawTextQuery, token: CancellationToken): Promise<search.ISearchCompleteStats>;
	$clearCache(cacheKey: string): Promise<void>;
}
```

**Methods:**
- `$enableExtensionHostSearch`: Enables extension-provided search
- `$getAIName`: Gets AI search provider name
- File and text search provision with AI support
- `$clearCache`: Clears search cache

**Usage Context:** Extensions providing custom search capabilities or AI-powered search.

### ExtHostExtensionServiceShape

Manages extension lifecycle and remote authority resolution.

```typescript
export interface ExtHostExtensionServiceShape {
	$resolveAuthority(remoteAuthority: string, resolveAttempt: number): Promise<Dto<IResolveAuthorityResult>>;
	$getCanonicalURI(remoteAuthority: string, uri: UriComponents): Promise<UriComponents | null>;
	$startExtensionHost(extensionsDelta: IExtensionDescriptionDelta): Promise<void>;
	$extensionTestsExecute(): Promise<number>;
	$activateByEvent(activationEvent: string, activationKind: ActivationKind): Promise<void>;
	$activate(extensionId: ExtensionIdentifier, reason: ExtensionActivationReason): Promise<boolean>;
	$setRemoteEnvironment(env: { [key: string]: string | null }): Promise<void>;
	$updateRemoteConnectionData(connectionData: IRemoteConnectionData): Promise<void>;
	$deltaExtensions(extensionsDelta: IExtensionDescriptionDelta): Promise<void>;
	$test_latency(n: number): Promise<number>;
	$test_up(b: VSBuffer): Promise<number>;
	$test_down(size: number): Promise<VSBuffer>;
}
```

**Methods:**
- **Remote Development**: Authority resolution, URI canonicalization
- **Extension Lifecycle**: Activation, testing, environment setup
- **Performance Testing**: Latency and bandwidth testing
- **Extension Management**: Delta updates, remote environment configuration

**Usage Context:** Core extension host functionality and remote development support.

### ExtHostAiRelatedInformationShape

Provides AI-related information for code assistance.

```typescript
export interface ExtHostAiRelatedInformationShape {
	$provideAiRelatedInformation(handle: number, query: string, token: CancellationToken): Promise<RelatedInformationResult[]>;
}
```

**Methods:**
- `$provideAiRelatedInformation`: Provides AI-relevant context information

**Usage Context:** Extensions enhancing AI capabilities with domain-specific context.

### ExtHostAiSettingsSearchShape

Provides AI-powered settings search.

```typescript
export interface ExtHostAiSettingsSearchShape {
	$startSearch(handle: number, query: string, option: AiSettingsSearchProviderOptions, token: CancellationToken): Promise<void>;
}
```

**Methods:**
- `$startSearch`: Initiates AI-powered settings search

**Usage Context:** Extensions providing intelligent settings discovery.

### ExtHostAiEmbeddingVectorShape

Provides vector embeddings for AI features.

```typescript
export interface ExtHostAiEmbeddingVectorShape {
	$provideAiEmbeddingVector(handle: number, strings: string[], token: CancellationToken): Promise<number[][]>;
}
```

**Methods:**
- `$provideAiEmbeddingVector`: Generates embedding vectors for text

**Usage Context:** Extensions providing semantic search or similarity features.

### ExtHostCodeMapperShape

Provides code mapping and transformation capabilities.

```typescript
export interface ExtHostCodeMapperShape {
	$mapCode(handle: number, request: ICodeMapperRequestDto, token: CancellationToken): Promise<ICodeMapperResult | null | undefined>;
}
```

**Methods:**
- `$mapCode`: Maps and transforms code based on requests

**Usage Context:** Extensions providing code generation, transformation, or mapping services.

---

This comprehensive documentation covers all ExtHost*Shape interfaces in VS Code's extension protocol, organized by functional areas. Each interface represents a contract between the main VS Code process and the extension host process, enabling rich extension functionality while maintaining process isolation and security.