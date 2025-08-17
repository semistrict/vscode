# VSCode RPC Protocol API Reference

## Overview

This document provides a complete API reference for the VSCode RPC protocol, including all interfaces, classes, and types used for inter-process communication between the main workbench process and extension host processes.

## Table of Contents

1. [Core Protocol Interfaces](#core-protocol-interfaces)
2. [MainThread Service Interfaces](#mainthread-service-interfaces)
3. [ExtHost Service Interfaces](#exthost-service-interfaces)
4. [Data Transfer Objects (DTOs)](#data-transfer-objects-dtos)
5. [Type Definitions](#type-definitions)
6. [Enums and Constants](#enums-and-constants)
7. [Usage Examples](#usage-examples)

## Core Protocol Interfaces

### IRPCProtocol

The main interface for RPC communication (`src/vs/workbench/services/extensions/common/proxyIdentifier.ts`).

```typescript
interface IRPCProtocol {
  /**
   * Returns a proxy to an object addressable/named in the extension host process or in the renderer process.
   */
  getProxy<T>(identifier: ProxyIdentifier<T>): Proxied<T>;

  /**
   * Register manually created instance.
   */
  set<T, R extends T>(identifier: ProxyIdentifier<T>, instance: R): R;

  /**
   * Assert these identifiers are already registered via `.set`.
   */
  assertRegistered(identifiers: ProxyIdentifier<any>[]): void;

  /**
   * Wait for the write buffer (if applicable) to become empty.
   */
  drain(): Promise<void>;

  dispose(): void;
}
```

### IMessagePassingProtocol

The underlying transport interface (`src/vs/base/parts/ipc/common/ipc.ts`).

```typescript
interface IMessagePassingProtocol {
  send(buffer: VSBuffer): void;
  onMessage: Event<VSBuffer>;
  /**
   * Wait for the write buffer (if applicable) to become empty.
   */
  drain?(): Promise<void>;
}
```

### IRPCProtocolLogger

Interface for logging RPC communication.

```typescript
interface IRPCProtocolLogger {
  logIncoming(msgLength: number, req: number, initiator: RequestInitiator, str: string, data?: any): void;
  logOutgoing(msgLength: number, req: number, initiator: RequestInitiator, str: string, data?: any): void;
}
```

### IMainContext

Main thread communication context.

```typescript
export interface IMainContext extends IRPCProtocol {
}
```

## MainThread Service Interfaces

MainThread interfaces define the API surface available to extensions from the main VS Code process.

### Core Services

#### MainThreadClipboardShape
Provides clipboard access functionality.

```typescript
export interface MainThreadClipboardShape extends IDisposable {
	$readText(): Promise<string>;
	$writeText(value: string): Promise<void>;
}
```

#### MainThreadCommandsShape
Manages command registration and execution.

```typescript
export interface MainThreadCommandsShape extends IDisposable {
	$registerCommand(id: string): void;
	$unregisterCommand(id: string): void;
	$fireCommandActivationEvent(id: string): void;
	$executeCommand(id: string, args: any[] | SerializableObjectWithBuffers<any[]>, retry: boolean): Promise<unknown | undefined>;
	$getCommands(): Promise<string[]>;
}
```

#### MainThreadConfigurationShape
Handles configuration updates and modifications.

```typescript
export interface MainThreadConfigurationShape extends IDisposable {
	$updateConfigurationOption(target: ConfigurationTarget | null, key: string, value: unknown, overrides: IConfigurationOverrides | undefined, scopeToLanguage: boolean | undefined): Promise<void>;
	$removeConfigurationOption(target: ConfigurationTarget | null, key: string, overrides: IConfigurationOverrides | undefined, scopeToLanguage: boolean | undefined): Promise<void>;
}
```

#### MainThreadConsoleShape
Routes extension host log messages to the main process console.

```typescript
export interface MainThreadConsoleShape extends IDisposable {
	$logExtensionHostMessage(msg: IRemoteConsoleLog): void;
}
```

#### MainThreadErrorsShape
Handles unexpected errors from the extension host.

```typescript
export interface MainThreadErrorsShape extends IDisposable {
	$onUnexpectedError(err: any | SerializedError): void;
}
```

### Authentication & Security

#### MainThreadAuthenticationShape
Manages authentication providers and sessions.

```typescript
export interface MainThreadAuthenticationShape extends IDisposable {
	$registerAuthenticationProvider(id: string, label: string, supportsMultipleAccounts: boolean, supportedAuthorizationServers?: UriComponents[], supportsChallenges?: boolean): Promise<void>;
	$unregisterAuthenticationProvider(id: string): Promise<void>;
	$ensureProvider(id: string): Promise<void>;
	$sendDidChangeSessions(providerId: string, event: AuthenticationSessionsChangeEvent): Promise<void>;
	$getSession(providerId: string, scopeListOrRequest: ReadonlyArray<string> | AuthenticationSessionRequest, extensionId: string, extensionName: string, options: AuthenticationGetSessionOptions): Promise<AuthenticationSession | undefined>;
	$getAccounts(providerId: string): Promise<ReadonlyArray<AuthenticationSessionAccount>>;
	$removeSession(providerId: string, sessionId: string): Promise<void>;
	$waitForUriHandler(expectedUri: UriComponents): Promise<UriComponents>;
	$showContinueNotification(message: string): Promise<boolean>;
	$showDeviceCodeModal(userCode: string, verificationUri: string): Promise<boolean>;
	$promptForClientRegistration(authorizationServerUrl: string): Promise<{ clientId: string; clientSecret?: string } | undefined>;
	$registerDynamicAuthenticationProvider(id: string, label: string, authorizationServer: UriComponents, clientId: string, clientSecret?: string): Promise<void>;
	$setSessionsForDynamicAuthProvider(authProviderId: string, clientId: string, sessions: (IAuthorizationTokenResponse & { created_at: number })[]): Promise<void>;
	$sendDidChangeDynamicProviderInfo({ providerId, clientId, authorizationServer, label, clientSecret }: { providerId: string; clientId?: string; authorizationServer?: UriComponents; label?: string; clientSecret?: string }): Promise<void>;
}
```

#### MainThreadSecretStateShape
Provides secure storage for extension secrets.

```typescript
export interface MainThreadSecretStateShape extends IDisposable {
	$getPassword(extensionId: string, key: string): Promise<string | undefined>;
	$setPassword(extensionId: string, key: string, value: string): Promise<void>;
	$deletePassword(extensionId: string, key: string): Promise<void>;
	$getKeys(extensionId: string): Promise<string[]>;
}
```

### Document Management

#### MainThreadDocumentsShape
Manages document creation, opening, and saving operations.

```typescript
export interface MainThreadDocumentsShape extends IDisposable {
	$tryCreateDocument(options?: { language?: string; content?: string; encoding?: string }): Promise<UriComponents>;
	$tryOpenDocument(uri: UriComponents, options?: { encoding?: string }): Promise<UriComponents>;
	$trySaveDocument(uri: UriComponents): Promise<boolean>;
}
```

#### MainThreadDocumentContentProvidersShape
Manages virtual document content providers.

```typescript
export interface MainThreadDocumentContentProvidersShape extends IDisposable {
	$registerTextContentProvider(handle: number, scheme: string): void;
	$unregisterTextContentProvider(handle: number): void;
	$onVirtualDocumentChange(uri: UriComponents, value: string): Promise<void>;
}
```

#### MainThreadTextEditorsShape
Controls text editor behavior, decorations, and content.

```typescript
export interface MainThreadTextEditorsShape extends IDisposable {
	$tryShowTextDocument(resource: UriComponents, options: ITextDocumentShowOptions): Promise<string | undefined>;
	$registerTextEditorDecorationType(extensionId: ExtensionIdentifier, key: string, options: editorCommon.IDecorationRenderOptions): void;
	$removeTextEditorDecorationType(key: string): void;
	$tryShowEditor(id: string, position: EditorGroupColumn): Promise<void>;
	$tryHideEditor(id: string): Promise<void>;
	$trySetOptions(id: string, options: ITextEditorConfigurationUpdate): Promise<void>;
	$trySetDecorations(id: string, key: string, ranges: editorCommon.IDecorationOptions[]): Promise<void>;
	$trySetDecorationsFast(id: string, key: string, ranges: number[]): Promise<void>;
	$tryRevealRange(id: string, range: IRange, revealType: TextEditorRevealType): Promise<void>;
	$trySetSelections(id: string, selections: ISelection[]): Promise<void>;
	$tryApplyEdits(id: string, modelVersionId: number, edits: ISingleEditOperation[], opts: IApplyEditsOptions): Promise<boolean>;
	$tryInsertSnippet(id: string, modelVersionId: number, template: string, selections: readonly IRange[], opts: IUndoStopOptions): Promise<boolean>;
	$getDiffInformation(id: string): Promise<IChange[]>;
}
```

#### MainThreadBulkEditsShape
Handles workspace-wide edit operations.

```typescript
export interface MainThreadBulkEditsShape extends IDisposable {
	$tryApplyWorkspaceEdit(workspaceEditDto: SerializableObjectWithBuffers<IWorkspaceEditDto>, undoRedoGroupId?: number, respectAutoSaveConfig?: boolean): Promise<boolean>;
}
```

### Language Features

#### MainThreadLanguageFeaturesShape
Registers and manages language feature providers (completion, hover, etc.).

```typescript
export interface MainThreadLanguageFeaturesShape extends IDisposable {
	$unregister(handle: number): void;
	$registerDocumentSymbolProvider(handle: number, selector: IDocumentFilterDto[], label: string): void;
	$registerCodeLensSupport(handle: number, selector: IDocumentFilterDto[], eventHandle: number | undefined): void;
	$emitCodeLensEvent(eventHandle: number, event?: any): void;
	$registerDefinitionSupport(handle: number, selector: IDocumentFilterDto[]): void;
	$registerDeclarationSupport(handle: number, selector: IDocumentFilterDto[]): void;
	$registerImplementationSupport(handle: number, selector: IDocumentFilterDto[]): void;
	$registerTypeDefinitionSupport(handle: number, selector: IDocumentFilterDto[]): void;
	$registerHoverProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerEvaluatableExpressionProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerInlineValuesProvider(handle: number, selector: IDocumentFilterDto[], eventHandle: number | undefined): void;
	$emitInlineValuesEvent(eventHandle: number, event?: any): void;
	$registerDocumentHighlightProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerMultiDocumentHighlightProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerLinkedEditingRangeProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerReferenceSupport(handle: number, selector: IDocumentFilterDto[]): void;
	$registerCodeActionSupport(handle: number, selector: IDocumentFilterDto[], metadata: ICodeActionProviderMetadataDto, displayName: string, extensionID: string, supportsResolve: boolean): void;
	$registerPasteEditProvider(handle: number, selector: IDocumentFilterDto[], metadata: IPasteEditProviderMetadataDto): void;
	$registerDocumentFormattingSupport(handle: number, selector: IDocumentFilterDto[], extensionId: ExtensionIdentifier, displayName: string): void;
	$registerRangeFormattingSupport(handle: number, selector: IDocumentFilterDto[], extensionId: ExtensionIdentifier, displayName: string, supportRanges: boolean): void;
	$registerOnTypeFormattingSupport(handle: number, selector: IDocumentFilterDto[], autoFormatTriggerCharacters: string[], extensionId: ExtensionIdentifier): void;
	$registerNavigateTypeSupport(handle: number, supportsResolve: boolean): void;
	$registerRenameSupport(handle: number, selector: IDocumentFilterDto[], supportsResolveInitialValues: boolean): void;
	$registerNewSymbolNamesProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerDocumentSemanticTokensProvider(handle: number, selector: IDocumentFilterDto[], legend: languages.SemanticTokensLegend, eventHandle: number | undefined): void;
	$emitDocumentSemanticTokensEvent(eventHandle: number): void;
	$registerDocumentRangeSemanticTokensProvider(handle: number, selector: IDocumentFilterDto[], legend: languages.SemanticTokensLegend): void;
	$registerCompletionsProvider(handle: number, selector: IDocumentFilterDto[], triggerCharacters: string[], supportsResolveDetails: boolean, extensionId: ExtensionIdentifier): void;
	$registerInlineCompletionsSupport(handle: number, selector: IDocumentFilterDto[], supportsHandleDidShowCompletionItem: boolean, extensionId: string, extensionVersion: string, yieldToId: string | undefined, yieldsToExtensionIds: string[], displayName: string | undefined, debounceDelayMs: number | undefined, eventHandle: number | undefined): void;
	$emitInlineCompletionsChange(handle: number): void;
	$registerSignatureHelpProvider(handle: number, selector: IDocumentFilterDto[], metadata: ISignatureHelpProviderMetadataDto): void;
	$registerInlayHintsProvider(handle: number, selector: IDocumentFilterDto[], supportsResolve: boolean, eventHandle: number | undefined, displayName: string | undefined): void;
	$emitInlayHintsEvent(eventHandle: number): void;
	$registerDocumentLinkProvider(handle: number, selector: IDocumentFilterDto[], supportsResolve: boolean): void;
	$registerDocumentColorProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerFoldingRangeProvider(handle: number, selector: IDocumentFilterDto[], extensionId: ExtensionIdentifier, eventHandle: number | undefined): void;
	$emitFoldingRangeEvent(eventHandle: number, event?: any): void;
	$registerSelectionRangeProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerCallHierarchyProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerTypeHierarchyProvider(handle: number, selector: IDocumentFilterDto[]): void;
	$registerDocumentOnDropEditProvider(handle: number, selector: IDocumentFilterDto[], metadata?: IDocumentDropEditProviderMetadata): void;
	$resolvePasteFileData(handle: number, requestId: number, dataId: string): Promise<VSBuffer>;
	$resolveDocumentOnDropFileData(handle: number, requestId: number, dataId: string): Promise<VSBuffer>;
	$setLanguageConfiguration(handle: number, languageId: string, configuration: ILanguageConfigurationDto): void;
}
```

#### MainThreadLanguagesShape
Manages language-specific operations and status.

```typescript
export interface MainThreadLanguagesShape extends IDisposable {
	$changeLanguage(resource: UriComponents, languageId: string): Promise<void>;
	$tokensAtPosition(resource: UriComponents, position: IPosition): Promise<undefined | { type: StandardTokenType; range: IRange }>;
	$setLanguageStatus(handle: number, status: ILanguageStatus): void;
	$removeLanguageStatus(handle: number): void;
}
```

### UI Components

#### MainThreadQuickOpenShape
Manages QuickPick and InputBox UI components.

```typescript
export interface MainThreadQuickOpenShape extends IDisposable {
	$show(instance: number, options: quickInput.IPickOptions<TransferQuickPickItem>, token: CancellationToken): Promise<number | number[] | undefined>;
	$setItems(instance: number, items: TransferQuickPickItemOrSeparator[]): Promise<void>;
	$setError(instance: number, error: Error): Promise<void>;
	$input(options: IInputBoxOptions | undefined, validateInput: boolean, token: CancellationToken): Promise<string | undefined>;
	$createOrUpdate(params: TransferQuickInput): Promise<void>;
	$dispose(id: number): Promise<void>;
}
```

#### MainThreadStatusBarShape
Manages status bar items and tooltips.

```typescript
export interface MainThreadStatusBarShape extends IDisposable {
	$setEntry(id: string, statusId: string, extensionId: string | undefined, statusName: string, text: string, tooltip: IMarkdownString | string | undefined, hasTooltipProvider: boolean, command: ICommandDto | undefined, color: string | ThemeColor | undefined, backgroundColor: string | ThemeColor | undefined, alignLeft: boolean, priority: number | undefined, accessibilityInformation: IAccessibilityInformation | undefined): void;
	$disposeEntry(id: string): void;
}
```

#### MainThreadMessageServiceShape
Shows information, warning, and error messages to users.

```typescript
export interface MainThreadMessageServiceShape extends IDisposable {
	$showMessage(severity: Severity, message: string, options: MainThreadMessageOptions, commands: { title: string; isCloseAffordance: boolean; handle: number }[]): Promise<number | undefined>;
}
```

#### MainThreadTreeViewsShape
Manages custom tree view components in the sidebar.

```typescript
export interface MainThreadTreeViewsShape extends IDisposable {
	$registerTreeViewDataProvider(treeViewId: string, options: { showCollapseAll: boolean; canSelectMany: boolean; dropMimeTypes: readonly string[]; dragMimeTypes: readonly string[]; hasHandleDrag: boolean; hasHandleDrop: boolean; manuallyManageCheckboxes: boolean }): Promise<void>;
	$refresh(treeViewId: string, itemsToRefresh?: { [treeItemHandle: string]: ITreeItem }): Promise<void>;
	$reveal(treeViewId: string, itemInfo: { item: ITreeItem; parentChain: ITreeItem[] } | undefined, options: IRevealOptions): Promise<void>;
	$setMessage(treeViewId: string, message: string | IMarkdownString): void;
	$setTitle(treeViewId: string, title: string, description: string | undefined): void;
	$setBadge(treeViewId: string, badge: IViewBadge | undefined): void;
	$resolveDropFileData(destinationViewId: string, requestId: number, dataItemId: string): Promise<VSBuffer>;
	$disposeTree(treeViewId: string): Promise<void>;
}
```

### Webview & Custom Editors

#### MainThreadWebviewsShape
Core webview content and messaging operations.

```typescript
export interface MainThreadWebviewsShape extends IDisposable {
	$setHtml(handle: WebviewHandle, value: string): void;
	$setOptions(handle: WebviewHandle, options: IWebviewContentOptions): void;
	$postMessage(handle: WebviewHandle, value: string, ...buffers: VSBuffer[]): Promise<boolean>;
}
```

#### MainThreadWebviewPanelsShape
Manages webview panels (standalone webview windows).

```typescript
export interface MainThreadWebviewPanelsShape extends IDisposable {
	$createWebviewPanel(
		extension: WebviewExtensionDescription,
		handle: WebviewHandle,
		viewType: string,
		initData: IWebviewInitData,
		showOptions: WebviewPanelShowOptions,
	): void;
	$disposeWebview(handle: WebviewHandle): void;
	$reveal(handle: WebviewHandle, showOptions: WebviewPanelShowOptions): void;
	$setTitle(handle: WebviewHandle, value: string): void;
	$setIconPath(handle: WebviewHandle, value: IWebviewIconPath | undefined): void;

	$registerSerializer(viewType: string, options: { serializeBuffersForPostMessage: boolean }): void;
	$unregisterSerializer(viewType: string): void;
}
```

#### MainThreadCustomEditorsShape
Manages custom editor providers for specific file types.

```typescript
export interface MainThreadCustomEditorsShape extends IDisposable {
	$registerTextEditorProvider(extension: WebviewExtensionDescription, viewType: string, options: IWebviewPanelOptions, capabilities: CustomTextEditorCapabilities, serializeBuffersForPostMessage: boolean): void;
	$registerCustomEditorProvider(extension: WebviewExtensionDescription, viewType: string, options: IWebviewPanelOptions, supportsMultipleEditorsPerDocument: boolean, serializeBuffersForPostMessage: boolean): void;
	$unregisterEditorProvider(viewType: string): void;

	$onDidEdit(resource: UriComponents, viewType: string, editId: number, label: string | undefined): void;
	$onContentChange(resource: UriComponents, viewType: string): void;
}
```

### Terminal Integration

#### MainThreadTerminalServiceShape
Manages terminal instances and integration features.

```typescript
export interface MainThreadTerminalServiceShape extends IDisposable {
	$createTerminal(extHostTerminalId: string, config: TerminalLaunchConfig): Promise<void>;
	$dispose(id: ExtHostTerminalIdentifier): void;
	$hide(id: ExtHostTerminalIdentifier): void;
	$sendText(id: ExtHostTerminalIdentifier, text: string, shouldExecute: boolean): void;
	$show(id: ExtHostTerminalIdentifier, preserveFocus: boolean): void;
	$registerProcessSupport(isSupported: boolean): void;
	$registerProfileProvider(id: string, extensionIdentifier: string): void;
	$unregisterProfileProvider(id: string): void;
	$registerCompletionProvider(id: string, extensionIdentifier: string, ...triggerCharacters: string[]): void;
	$unregisterCompletionProvider(id: string): void;
	$registerQuickFixProvider(id: string, extensionIdentifier: string): void;
	$unregisterQuickFixProvider(id: string): void;
	$setEnvironmentVariableCollection(extensionIdentifier: string, persistent: boolean, collection: ISerializableEnvironmentVariableCollection | undefined, descriptionMap: ISerializableEnvironmentDescriptionMap): void;

	// Optional event toggles
	$startSendingDataEvents(): void;
	$stopSendingDataEvents(): void;
	$startSendingCommandEvents(): void;
	$stopSendingCommandEvents(): void;
	$startLinkProvider(): void;
	$stopLinkProvider(): void;

	// Process
	$sendProcessData(terminalId: number, data: string): void;
	$sendProcessReady(terminalId: number, pid: number, cwd: string, windowsPty: IProcessReadyWindowsPty | undefined): void;
	$sendProcessProperty(terminalId: number, property: IProcessProperty<any>): void;
	$sendProcessExit(terminalId: number, exitCode: number | undefined): void;
}
```

### Notebook Support

#### MainThreadNotebookShape
Core notebook functionality and cell status bars.

```typescript
export interface MainThreadNotebookShape extends IDisposable {
	$registerNotebookSerializer(handle: number, extension: notebookCommon.NotebookExtensionDescription, viewType: string, options: notebookCommon.TransientOptions, registration: notebookCommon.INotebookContributionData | undefined): void;
	$unregisterNotebookSerializer(handle: number): void;

	$registerNotebookCellStatusBarItemProvider(handle: number, eventHandle: number | undefined, viewType: string): Promise<void>;
	$unregisterNotebookCellStatusBarItemProvider(handle: number, eventHandle: number | undefined): Promise<void>;
	$emitCellStatusBarEvent(eventHandle: number): void;
}
```

#### MainThreadNotebookKernelsShape
Manages notebook execution kernels and variable inspection.

```typescript
export interface MainThreadNotebookKernelsShape extends IDisposable {
	$postMessage(handle: number, editorId: string | undefined, message: any): Promise<boolean>;
	$addKernel(handle: number, data: INotebookKernelDto2): Promise<void>;
	$updateKernel(handle: number, data: Partial<INotebookKernelDto2>): void;
	$removeKernel(handle: number): void;
	$updateNotebookPriority(handle: number, uri: UriComponents, value: number | undefined): void;

	$createExecution(handle: number, controllerId: string, uri: UriComponents, cellHandle: number): void;
	$updateExecution(handle: number, data: SerializableObjectWithBuffers<ICellExecuteUpdateDto[]>): void;
	$completeExecution(handle: number, data: SerializableObjectWithBuffers<ICellExecutionCompleteDto>): void;

	$createNotebookExecution(handle: number, controllerId: string, uri: UriComponents): void;
	$beginNotebookExecution(handle: number,): void;
	$completeNotebookExecution(handle: number): void;

	$addKernelDetectionTask(handle: number, notebookType: string): Promise<void>;
	$removeKernelDetectionTask(handle: number): void;

	$addKernelSourceActionProvider(handle: number, eventHandle: number, notebookType: string): Promise<void>;
	$removeKernelSourceActionProvider(handle: number, eventHandle: number): void;
	$emitNotebookKernelSourceActionsChangeEvent(eventHandle: number): void;
	$receiveVariable(requestId: string, variable: VariablesResult): void;
	$variablesUpdated(notebookUri: UriComponents): void;
}
```

### File System & Workspace

#### MainThreadFileSystemShape
Provides file system operations for virtual file systems.

```typescript
export interface MainThreadFileSystemShape extends IDisposable {
	$registerFileSystemProvider(handle: number, scheme: string, capabilities: files.FileSystemProviderCapabilities, readonlyMessage?: IMarkdownString): Promise<void>;
	$unregisterProvider(handle: number): void;
	$onFileSystemChange(handle: number, resource: IFileChangeDto[]): void;

	$stat(resource: UriComponents): Promise<files.IStat>;
	$readdir(resource: UriComponents): Promise<[string, files.FileType][]>;
	$readFile(resource: UriComponents): Promise<VSBuffer>;
	$writeFile(resource: UriComponents, content: VSBuffer): Promise<void>;
	$rename(resource: UriComponents, target: UriComponents, opts: files.IFileOverwriteOptions): Promise<void>;
	$copy(resource: UriComponents, target: UriComponents, opts: files.IFileOverwriteOptions): Promise<void>;
	$mkdir(resource: UriComponents): Promise<void>;
	$delete(resource: UriComponents, opts: files.IFileDeleteOptions): Promise<void>;

	$ensureActivation(scheme: string): Promise<void>;
}
```

#### MainThreadWorkspaceShape
Manages workspace operations, search, and folder management.

```typescript
export interface MainThreadWorkspaceShape extends IDisposable {
	$startFileSearch(includeFolder: UriComponents | null, options: IFileQueryBuilderOptions, token: CancellationToken): Promise<UriComponents[] | null>;
	$startTextSearch(query: search.IPatternInfo, folder: UriComponents | null, options: ITextQueryBuilderOptions, requestId: number, token: CancellationToken): Promise<ITextSearchComplete | null>;
	$checkExists(folders: readonly UriComponents[], includes: string[], token: CancellationToken): Promise<boolean>;
	$save(uri: UriComponents, options: { saveAs: boolean }): Promise<UriComponents | undefined>;
	$saveAll(includeUntitled?: boolean): Promise<boolean>;
	$updateWorkspaceFolders(extensionName: string, index: number, deleteCount: number, workspaceFoldersToAdd: { uri: UriComponents; name?: string }[]): Promise<void>;
	$resolveProxy(url: string): Promise<string | undefined>;
	$lookupAuthorization(authInfo: AuthInfo): Promise<Credentials | undefined>;
	$lookupKerberosAuthorization(url: string): Promise<string | undefined>;
	$loadCertificates(): Promise<string[]>;
	$requestWorkspaceTrust(options?: WorkspaceTrustRequestOptions): Promise<boolean | undefined>;
	$registerEditSessionIdentityProvider(handle: number, scheme: string): void;
	$unregisterEditSessionIdentityProvider(handle: number): void;
	$registerCanonicalUriProvider(handle: number, scheme: string): void;
	$unregisterCanonicalUriProvider(handle: number): void;
	$resolveDecoding(resource: UriComponents | undefined, options?: { encoding?: string }): Promise<{ preferredEncoding: string; guessEncoding: boolean; candidateGuessEncodings: string[] }>;
	$validateDetectedEncoding(resource: UriComponents | undefined, detectedEncoding: string, options?: { encoding?: string }): Promise<string>;
	$resolveEncoding(resource: UriComponents | undefined, options?: { encoding?: string }): Promise<{ encoding: string; addBOM: boolean }>;
}
```

### Source Control Management

#### MainThreadSCMShape
Manages source control providers and repository operations.

```typescript
export interface MainThreadSCMShape extends IDisposable {
	$registerSourceControl(handle: number, parentHandle: number | undefined, id: string, label: string, rootUri: UriComponents | undefined, iconPath: UriComponents | { light: UriComponents; dark: UriComponents } | ThemeIcon | undefined, inputBoxDocumentUri: UriComponents): Promise<void>;
	$updateSourceControl(handle: number, features: SCMProviderFeatures): Promise<void>;
	$unregisterSourceControl(handle: number): Promise<void>;

	$registerGroups(sourceControlHandle: number, groups: [number /*handle*/, string /*id*/, string /*label*/, SCMGroupFeatures, /* multiDiffEditorEnableViewChanges */ boolean][], splices: SCMRawResourceSplices[]): Promise<void>;
	$updateGroup(sourceControlHandle: number, handle: number, features: SCMGroupFeatures): Promise<void>;
	$updateGroupLabel(sourceControlHandle: number, handle: number, label: string): Promise<void>;
	$unregisterGroup(sourceControlHandle: number, handle: number): Promise<void>;

	$spliceResourceStates(sourceControlHandle: number, splices: SCMRawResourceSplices[]): Promise<void>;

	$setInputBoxValue(sourceControlHandle: number, value: string): Promise<void>;
	$setInputBoxPlaceholder(sourceControlHandle: number, placeholder: string): Promise<void>;
	$setInputBoxEnablement(sourceControlHandle: number, enabled: boolean): Promise<void>;
	$setInputBoxVisibility(sourceControlHandle: number, visible: boolean): Promise<void>;
	$showValidationMessage(sourceControlHandle: number, message: string | IMarkdownString, type: InputValidationType): Promise<void>;
	$setValidationProviderIsEnabled(sourceControlHandle: number, enabled: boolean): Promise<void>;

	$onDidChangeHistoryProviderCurrentHistoryItemRefs(sourceControlHandle: number, historyItemRef?: SCMHistoryItemRefDto, historyItemRemoteRef?: SCMHistoryItemRefDto, historyItemBaseRef?: SCMHistoryItemRefDto): Promise<void>;
	$onDidChangeHistoryProviderHistoryItemRefs(sourceControlHandle: number, historyItemRefs: SCMHistoryItemRefsChangeEventDto): Promise<void>;
}
```

### Testing Framework

#### MainThreadTestingShape
Manages test controllers, execution, and results.

```typescript
export interface MainThreadTestingShape {
	// --- test lifecycle:

	/** Registers that there's a test controller with the given ID */
	$registerTestController(controllerId: string, label: string, capability: TestControllerCapability): void;
	/** Updates the label of an existing test controller. */
	$updateController(controllerId: string, patch: ITestControllerPatch): void;
	/** Diposes of the test controller with the given ID */
	$unregisterTestController(controllerId: string): void;
	/** Requests tests published to VS Code. */
	$subscribeToDiffs(): void;
	/** Stops requesting tests published to VS Code. */
	$unsubscribeFromDiffs(): void;
	/** Publishes that new tests were available on the given source. */
	$publishDiff(controllerId: string, diff: TestsDiffOp.Serialized[]): void;
	/** Gets coverage details from a test result. */
	$getCoverageDetails(resultId: string, taskIndex: number, uri: UriComponents, token: CancellationToken): Promise<CoverageDetails.Serialized[]>;

	// --- test run configurations:

	/** Called when a new test run configuration is available */
	$publishTestRunProfile(config: ITestRunProfile): void;
	/** Updates an existing test run configuration */
	$updateTestRunConfig(controllerId: string, configId: number, update: Partial<ITestRunProfile>): void;
	/** Removes a previously-published test run config */
	$removeTestProfile(controllerId: string, configId: number): void;


	// --- test run handling:

	/** Request by an extension to run tests. */
	$runTests(req: ResolvedTestRunRequest, token: CancellationToken): Promise<string>;
	/**
	 * Adds tests to the run. The tests are given in descending depth. The first
	 * item will be a previously-known test, or a test root.
	 */
	$addTestsToRun(controllerId: string, runId: string, tests: ITestItem.Serialized[]): void;
	/** Updates the state of a test run in the given run. */
	$updateTestStateInRun(runId: string, taskId: string, testId: string, state: TestResultState, duration?: number): void;
	/** Appends a message to a test in the run. */
	$appendTestMessagesInRun(runId: string, taskId: string, testId: string, messages: ITestMessage.Serialized[]): void;
	/** Appends raw output to the test run.. */
	$appendOutputToRun(runId: string, taskId: string, output: VSBuffer, location?: ILocationDto, testId?: string): void;
	/** Triggered when coverage is added to test results. */
	$appendCoverage(runId: string, taskId: string, coverage: IFileCoverage.Serialized): void;
	/** Signals a task in a test run started. */
	$startedTestRunTask(runId: string, task: ITestRunTask): void;
	/** Signals a task in a test run ended. */
	$finishedTestRunTask(runId: string, taskId: string): void;
	/** Start a new extension-provided test run. */
	$startedExtensionTestRun(req: ExtensionRunTestsRequest): void;
	/** Signals that an extension-provided test run finished. */
	$finishedExtensionTestRun(runId: string): void;
	/** Marks a test (or controller) as retired in all results. */
	$markTestRetired(testIds: string[] | undefined): void;
}
```

### AI & Language Models

#### MainThreadLanguageModelsShape
Manages AI language model providers and chat functionality.

```typescript
export interface MainThreadLanguageModelsShape extends IDisposable {
	$registerLanguageModelProvider(vendor: string): void;
	$onLMProviderChange(vendor: string): void;
	$unregisterProvider(vendor: string): void;
	$tryStartChatRequest(extension: ExtensionIdentifier, modelIdentifier: string, requestId: number, messages: SerializableObjectWithBuffers<IChatMessage[]>, options: {}, token: CancellationToken): Promise<void>;
	$reportResponsePart(requestId: number, chunk: SerializableObjectWithBuffers<IChatResponsePart | IChatResponsePart[]>): Promise<void>;
	$reportResponseDone(requestId: number, error: SerializedError | undefined): Promise<void>;
	$selectChatModels(selector: ILanguageModelChatSelector): Promise<string[]>;
	$countTokens(modelId: string, value: string | IChatMessage, token: CancellationToken): Promise<number>;
	$fileIsIgnored(uri: UriComponents, token: CancellationToken): Promise<boolean>;
	$registerFileIgnoreProvider(handle: number): void;
	$unregisterFileIgnoreProvider(handle: number): void;
}
```

#### MainThreadChatAgentsShape2
Manages chat agents and conversational AI features.

```typescript
export interface MainThreadChatAgentsShape2 extends IChatAgentProgressShape, IDisposable {
	$registerAgent(handle: number, extension: ExtensionIdentifier, id: string, metadata: IExtensionChatAgentMetadata, dynamicProps: IDynamicChatAgentProps | undefined): void;
	$registerChatParticipantDetectionProvider(handle: number): void;
	$unregisterChatParticipantDetectionProvider(handle: number): void;
	$registerRelatedFilesProvider(handle: number, metadata: IChatRelatedFilesProviderMetadata): void;
	$unregisterRelatedFilesProvider(handle: number): void;
	$registerAgentCompletionsProvider(handle: number, id: string, triggerCharacters: string[]): void;
	$unregisterAgentCompletionsProvider(handle: number, id: string): void;
	$updateAgent(handle: number, metadataUpdate: IExtensionChatAgentMetadata): void;
	$unregisterAgent(handle: number): void;

	$transferActiveChatSession(toWorkspace: UriComponents): void;
}
```

### Extensions & System

#### MainThreadExtensionServiceShape
Manages extension lifecycle and activation.

```typescript
export interface MainThreadExtensionServiceShape extends IDisposable {
	$getExtension(extensionId: string): Promise<Dto<IExtensionDescription> | undefined>;
	$activateExtension(extensionId: ExtensionIdentifier, reason: ExtensionActivationReason): Promise<void>;
	$onWillActivateExtension(extensionId: ExtensionIdentifier): Promise<void>;
	$onDidActivateExtension(extensionId: ExtensionIdentifier, codeLoadingTime: number, activateCallTime: number, activateResolvedTime: number, activationReason: ExtensionActivationReason): void;
	$onExtensionActivationError(extensionId: ExtensionIdentifier, error: SerializedError, missingExtensionDependency: MissingExtensionDependency | null): Promise<void>;
	$onExtensionRuntimeError(extensionId: ExtensionIdentifier, error: SerializedError): void;
	$setPerformanceMarks(marks: performance.PerformanceMark[]): Promise<void>;
	$asBrowserUri(uri: UriComponents): Promise<UriComponents>;
}
```

#### MainThreadTelemetryShape
Collects telemetry data from extensions.

```typescript
export interface MainThreadTelemetryShape extends IDisposable {
	$publicLog(eventName: string, data?: any): void;
	$publicLog2<E extends ClassifiedEvent<OmitMetadata<T>> = never, T extends IGDPRProperty = never>(eventName: string, data?: StrictPropertyCheck<T, E>): void;
}
```

#### MainThreadStorageShape
Provides persistent storage for extensions.

```typescript
export interface MainThreadStorageShape extends IDisposable {
	$initializeExtensionStorage(shared: boolean, extensionId: string): Promise<string | undefined>;
	$setValue(shared: boolean, extensionId: string, value: object): Promise<void>;
	$registerExtensionStorageKeysToSync(extension: IExtensionIdWithVersion, keys: string[]): void;
}
```

## ExtHost Service Interfaces

ExtHost interfaces define the API surface implemented by extensions in the extension host process.

### Status Bar and UI

#### ExtHostStatusBarShape
Extension host status bar management.

```typescript
export interface ExtHostStatusBarShape {
	$setEntry(id: string, statusId: string, extensionId: string | undefined, statusName: string, text: string, tooltip: IMarkdownString | string | undefined, command: ICommandDto | undefined, color: string | ThemeColor | undefined, backgroundColor: string | ThemeColor | undefined, alignLeft: boolean, priority: number | undefined, accessibilityInformation: IAccessibilityInformation | undefined): void;
	$disposeEntry(id: string): void;
}
```

### Webviews and Custom Editors

#### ExtHostWebviewsShape
Extension host webview management.

```typescript
export interface ExtHostWebviewsShape {
	$onMessage(handle: WebviewHandle, jsonMessage: string, ...buffers: VSBuffer[]): void;
	$onMissingCsp(handle: WebviewHandle, extensionId: string): void;
}
```

#### ExtHostWebviewPanelsShape
Extension host webview panel management.

```typescript
export interface ExtHostWebviewPanelsShape {
	$onDidChangeWebviewPanelViewStates(newStates: WebviewPanelViewStateData): void;
	$onDidDisposeWebviewPanel(handle: WebviewHandle): Promise<void>;
	$deserializeWebviewPanel(
		webviewHandle: WebviewHandle,
		viewType: string,
		initData: {
			title: string;
			state: any;
			panelOptions: IWebviewPanelOptions;
			webviewOptions: IWebviewContentOptions;
		},
		position: EditorGroupColumn
	): Promise<void>;
}
```

#### ExtHostCustomEditorsShape
Extension host custom editor management.

```typescript
export interface ExtHostCustomEditorsShape {
	$resolveWebviewEditor(
		resource: UriComponents,
		handle: WebviewHandle,
		viewType: string,
		initData: {
			title: string;
			contentOptions: IWebviewContentOptions;
			options: IWebviewPanelOptions;
		},
		position: EditorGroupColumn,
		cancellation: CancellationToken
	): Promise<void>;

	$createCustomDocument(resource: UriComponents, viewType: string, backupId: string | undefined, untitledDocumentData: VSBuffer | undefined, cancellation: CancellationToken): Promise<{ editable: boolean }>;
	$disposeCustomDocument(resource: UriComponents, viewType: string): Promise<void>;

	$undo(resource: UriComponents, viewType: string, editId: number, isDirty: boolean): Promise<void>;
	$redo(resource: UriComponents, viewType: string, editId: number, isDirty: boolean): Promise<void>;
	$revert(resource: UriComponents, viewType: string, cancellation: CancellationToken): Promise<void>;
	$onSave(resource: UriComponents, viewType: string, cancellation: CancellationToken): Promise<void>;
	$onSaveAs(resource: UriComponents, viewType: string, targetResource: UriComponents, cancellation: CancellationToken): Promise<void>;

	$backup(resource: UriComponents, viewType: string, cancellation: CancellationToken): Promise<string>;
}
```

### AI and Language Models

#### ExtHostLanguageModelsShape
Extension host language model integration.

```typescript
export interface ExtHostLanguageModelsShape {
	$provideLanguageModelResponse(handle: number, requestId: number, messages: IChatMessage[], options: {}, token: CancellationToken): Promise<void>;
	$handleProgressChunk(requestId: number, chunk: IChatResponseFragment): Promise<void>;
	$provideChatModelDetection(): Promise<IChatModel[]>;
	$provideLanguageModelChatResponse(handle: number, requestId: number, messages: IChatMessage[], options: {}, token: CancellationToken): Promise<void>;
}
```

#### ExtHostChatAgentsShape2
Extension host chat agent management.

```typescript
export interface ExtHostChatAgentsShape2 {
	$invokeAgent(handle: number, request: IChatAgentRequest, context: { history: IChatMessage[] }, token: CancellationToken): Promise<IChatAgentResult>;
	$provideAgentCompletions(handle: number, query: string, token: CancellationToken): Promise<IChatAgentCompletionItem[]>;
	$invokeCompletionProvider(handle: number, query: string, token: CancellationToken): Promise<IChatAgentCompletionItem[]>;
	$provideFollowups(handle: number, request: IChatAgentRequest, result: IChatAgentResult, context: { history: IChatMessage[] }, token: CancellationToken): Promise<IChatFollowup[]>;
	$acceptFeedback(handle: number, result: IChatAgentResult, vote: IChatVoteAction): void;
	$acceptAction(handle: number, result: IChatAgentResult, event: IChatUserActionEvent): void;
	$invokeHere(handle: number, request: IChatAgentRequest, context: { history: IChatMessage[] }, token: CancellationToken): Promise<IChatAgentResult>;
	$provideRelatedFiles(handle: number, request: IChatAgentRequest, context: { history: IChatMessage[] }, token: CancellationToken): Promise<IChatRelatedFile[]>;
	$provideChatParticipantDetection(handle: number, request: { prompt: string }, history: IChatMessage[], options: {}, token: CancellationToken): Promise<IChatParticipantDetectionResult>;
}
```

### Commands and Configuration

#### ExtHostCommandsShape
Extension host command execution.

```typescript
export interface ExtHostCommandsShape {
	$executeContributedCommand<T>(id: string, args: any[]): Promise<T>;
	$getContributedCommandHandlerDescriptions(): Promise<{ [id: string]: string | ICommandHandlerDescription }>;
}
```

#### ExtHostConfigurationShape
Extension host configuration management.

```typescript
export interface ExtHostConfigurationShape {
	$initializeConfiguration(data: IConfigurationInitData): void;
	$acceptConfigurationChanged(data: IConfigurationInitData, change: IConfigurationChange): void;
}
```

### Documents and Editors

#### ExtHostDocumentsShape
Extension host document lifecycle management.

```typescript
export interface ExtHostDocumentsShape {
	$acceptDocumentsAndEditorsDelta(delta: IDocumentsAndEditorsDelta): void;
	$acceptModelModeChanged(uri: UriComponents, oldModeId: string, newModeId: string): void;
	$acceptModelSaved(uri: UriComponents): void;
	$acceptDirtyStateChanged(uri: UriComponents, isDirty: boolean): void;
	$acceptModelChanged(uri: UriComponents, e: ISerializedModelContentChangedEvent, isDirty: boolean): void;
}
```

#### ExtHostEditorsShape
Extension host editor state management.

```typescript
export interface ExtHostEditorsShape {
	$acceptEditorPropertiesChanged(id: string, props: IEditorPropertiesChangeData): void;
	$acceptEditorPositionData(data: ITextEditorPositionData): void;
}
```

### Tree Views and Workspace

#### ExtHostTreeViewsShape
Extension host tree view data provision.

```typescript
export interface ExtHostTreeViewsShape {
	$getChildren(treeViewId: string, treeItemHandle?: string): Promise<ITreeItem[] | undefined>;
	$getParent(treeViewId: string, treeItemHandle: string): Promise<ITreeItem | undefined>;
	$resolveTreeItem(treeViewId: string, treeItemHandle: string, token: CancellationToken): Promise<ITreeItem | undefined>;
	$setExpanded(treeViewId: string, treeItemHandle: string, expanded: boolean): Promise<void>;
	$setSelection(treeViewId: string, treeItemHandles: string[]): Promise<void>;
	$setVisible(treeViewId: string, isVisible: boolean): Promise<void>;
	$hasResolve(treeViewId: string): Promise<boolean>;
	$resolve(treeViewId: string, treeItemHandle: string, token: CancellationToken): Promise<ITreeItem | undefined>;
	$handleDrop(destinationViewId: string, requestId: number, treeDataTransfer: DataTransferDTO, targetTreeItem: string | undefined, token: CancellationToken, operationUuid?: string): Promise<void>;
	$handleDrag(sourceViewId: string, sourceTreeItemHandles: string[], operationUuid: string, token: CancellationToken): Promise<DataTransferDTO | undefined>;
}
```

#### ExtHostWorkspaceShape
Extension host workspace operations.

```typescript
export interface ExtHostWorkspaceShape {
	$initializeWorkspace(data: IWorkspaceData | null, isRemote: boolean): void;
	$acceptWorkspaceData(data: IWorkspaceData | null): void;
	$handleTextSearchResult(result: search.IRawFileMatch2, requestId: number): void;
	$handleTextSearchResult(result: search.IRawTextSearchResult, requestId: number): void;
	$handleFileMatchResult(result: search.IRawFileMatch2, requestId: number): void;
	$handleTelemetry(eventName: string, data: any): void;
	$onFileSystemChange(events: FileSystemEvents): void;
	$handleWorkspaceEdit(edit: IWorkspaceEditDto): Promise<boolean>;
	$requestFileEdit(uri: UriComponents): Promise<boolean>;
	$requestWorkspaceEdit(edit: IWorkspaceEditDto): Promise<boolean>;
	$lookupAuthorization(authInfo: AuthInfo): Promise<Credentials | undefined>;
	$lookupKerberosAuthorization(url: string): Promise<string | undefined>;
}
```

### File System and Storage

#### ExtHostFileSystemShape
Extension host file system provider implementation.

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
	$watch(handle: number, session: number, resource: UriComponents, opts: IWatchOptions): void;
	$unwatch(handle: number, session: number): void;
	$open(handle: number, resource: UriComponents, opts: files.IFileOpenOptions): Promise<number>;
	$close(handle: number, fd: number): Promise<void>;
	$read(handle: number, fd: number, pos: number, length: number): Promise<VSBuffer>;
	$write(handle: number, fd: number, pos: number, data: VSBuffer): Promise<number>;
}
```

#### ExtHostStorageShape
Extension host storage operations.

```typescript
export interface ExtHostStorageShape {
	$acceptValue(shared: boolean, extensionId: string, value: object | undefined): void;
}
```

### Authentication and Security

#### ExtHostAuthenticationShape
Extension host authentication provider implementation.

```typescript
export interface ExtHostAuthenticationShape {
	$createSession(providerId: string, scopes: string[], extensionId: string, extensionName: string, options: IAuthenticationCreateSessionOptions): Promise<AuthenticationSession>;
	$removeSession(providerId: string, sessionId: string): Promise<void>;
	$getSessions(providerId: string, scopes?: string[], options?: IAuthenticationGetSessionsOptions): Promise<ReadonlyArray<AuthenticationSession>>;
	$onDidChangeAuthenticationSessions(providerId: string, label: string): Promise<void>;
	$setTrustedExtensionAndAccountPreference(providerId: string, extensionId: string, extensionName: string, sessionId: string): Promise<void>;
	$requestNewSession(providerId: string, scopes: string[], extensionId: string, extensionName: string, options: IAuthenticationCreateSessionOptions): Promise<void>;
	$getSessionAccessToken(providerId: string, sessionId: string): Promise<string>;
}
```

#### ExtHostSecretStateShape
Extension host secret storage operations.

```typescript
export interface ExtHostSecretStateShape {
	$onDidChangePassword(e: { extensionId: string; key: string }): void;
}
```

### Language Features

#### ExtHostLanguageFeaturesShape
Extension host language feature provider implementations.

```typescript
export interface ExtHostLanguageFeaturesShape {
	$provideDocumentSymbols(handle: number, resource: UriComponents, token: CancellationToken): Promise<languages.DocumentSymbol[] | undefined>;
	$provideCodeLenses(handle: number, resource: UriComponents, token: CancellationToken): Promise<languages.CodeLens[] | undefined>;
	$resolveCodeLens(handle: number, codeLens: languages.CodeLens, token: CancellationToken): Promise<languages.CodeLens | undefined>;
	$releaseCodeLenses(handle: number, cacheId: number): void;
	$provideDefinition(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.Definition | undefined>;
	$provideDeclaration(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.Declaration | undefined>;
	$provideImplementation(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.Definition | undefined>;
	$provideTypeDefinition(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.Definition | undefined>;
	$provideHover(handle: number, resource: UriComponents, position: IPosition, context: languages.HoverContext, token: CancellationToken): Promise<languages.Hover | undefined>;
	$provideEvaluatableExpression(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.EvaluatableExpression | undefined>;
	$provideInlineValues(handle: number, resource: UriComponents, range: IRange, context: IInlineValueContextDto, token: CancellationToken): Promise<languages.InlineValue[] | undefined>;
	$provideDocumentHighlights(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.DocumentHighlight[] | undefined>;
	$provideMultiDocumentHighlights(handle: number, resource: UriComponents, position: IPosition, otherResources: UriComponents[], token: CancellationToken): Promise<languages.MultiDocumentHighlight[] | undefined>;
	$provideLinkedEditingRanges(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.LinkedEditingRanges | undefined>;
	$provideReferences(handle: number, resource: UriComponents, position: IPosition, context: languages.ReferenceContext, token: CancellationToken): Promise<languages.Location[] | undefined>;
	$provideCodeActions(handle: number, resource: UriComponents, rangeOrSelection: IRange | ISelection, context: languages.CodeActionContext, token: CancellationToken): Promise<ICodeActionListDto | undefined>;
	$resolveCodeAction(handle: number, cacheId: ChainedCacheId, token: CancellationToken): Promise<IWorkspaceEditDto | undefined>;
	$releaseCodeActions(handle: number, cacheId: number): void;
	$providePasteEdits(handle: number, requestId: number, resource: UriComponents, ranges: IRange[], dataTransfer: DataTransferDTO, context: IDocumentPasteContextDto, token: CancellationToken): Promise<IPasteEditDto[] | undefined>;
	$resolvePasteEdit(handle: number, edit: IPasteEditDto, token: CancellationToken): Promise<IPasteEditDto | undefined>;
	$provideDocumentFormattingEdits(handle: number, resource: UriComponents, options: languages.FormattingOptions, token: CancellationToken): Promise<ISingleEditOperation[] | undefined>;
	$provideDocumentRangeFormattingEdits(handle: number, resource: UriComponents, range: IRange, options: languages.FormattingOptions, token: CancellationToken): Promise<ISingleEditOperation[] | undefined>;
	$provideDocumentRangesFormattingEdits(handle: number, resource: UriComponents, ranges: IRange[], options: languages.FormattingOptions, token: CancellationToken): Promise<ISingleEditOperation[] | undefined>;
	$provideOnTypeFormattingEdits(handle: number, resource: UriComponents, position: IPosition, ch: string, options: languages.FormattingOptions, token: CancellationToken): Promise<ISingleEditOperation[] | undefined>;
	$provideWorkspaceSymbols(handle: number, search: string, token: CancellationToken): Promise<IWorkspaceSymbol[] | undefined>;
	$resolveWorkspaceSymbol(handle: number, symbol: IWorkspaceSymbol, token: CancellationToken): Promise<IWorkspaceSymbol | undefined>;
	$provideRenameEdits(handle: number, resource: UriComponents, position: IPosition, newName: string, token: CancellationToken): Promise<IWorkspaceEditDto | undefined>;
	$resolveRenameLocation(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<languages.RenameLocation | undefined>;
	$provideNewSymbolNames(handle: number, resource: UriComponents, range: IRange, token: CancellationToken): Promise<languages.NewSymbolName[] | undefined>;
	$provideDocumentSemanticTokens(handle: number, resource: UriComponents, previousResultId: number, token: CancellationToken): Promise<VSBuffer | null>;
	$releaseDocumentSemanticTokens(handle: number, semanticColoringResultId: number): void;
	$provideDocumentRangeSemanticTokens(handle: number, resource: UriComponents, range: IRange, token: CancellationToken): Promise<VSBuffer | null>;
	$provideCompletionItems(handle: number, resource: UriComponents, position: IPosition, context: languages.CompletionContext, token: CancellationToken): Promise<ISuggestResultDto | undefined>;
	$resolveCompletionItem(handle: number, cacheId: ChainedCacheId, token: CancellationToken): Promise<ISuggestDataDto | undefined>;
	$releaseCompletionItems(handle: number, cacheId: number): void;
	$provideInlineCompletions(handle: number, resource: UriComponents, position: IPosition, context: languages.InlineCompletionContext, token: CancellationToken): Promise<IdentifiableInlineCompletions | undefined>;
	$provideInlineEditsForRange(handle: number, resource: UriComponents, range: IRange, context: languages.InlineCompletionContext, token: CancellationToken): Promise<IdentifiableInlineCompletions | undefined>;
	$handleInlineCompletionDidShow(handle: number, pid: number, idx: number, updatedInsertText: string): void;
	$handleInlineCompletionPartialAccept(handle: number, pid: number, idx: number, acceptedCharacters: number, info: languages.PartialAcceptInfo): void;
	$freeInlineCompletionsList(handle: number, pid: number): void;
	$provideSignatureHelp(handle: number, resource: UriComponents, position: IPosition, context: ISignatureHelpContextDto, token: CancellationToken): Promise<ISignatureHelpDto | undefined>;
	$releaseSignatureHelp(handle: number, cacheId: number): void;
	$provideInlayHints(handle: number, resource: UriComponents, range: IRange, token: CancellationToken): Promise<languages.InlayHint[] | undefined>;
	$resolveInlayHint(handle: number, hint: languages.InlayHint, token: CancellationToken): Promise<languages.InlayHint | undefined>;
	$provideDocumentLinks(handle: number, resource: UriComponents, token: CancellationToken): Promise<languages.DocumentLink[] | undefined>;
	$resolveDocumentLink(handle: number, link: languages.DocumentLink, token: CancellationToken): Promise<languages.DocumentLink | undefined>;
	$provideDocumentColors(handle: number, resource: UriComponents, token: CancellationToken): Promise<languages.IColorInformation[] | undefined>;
	$provideColorPresentations(handle: number, resource: UriComponents, colorInfo: languages.IColorInformation, token: CancellationToken): Promise<languages.IColorPresentation[] | undefined>;
	$provideFoldingRanges(handle: number, resource: UriComponents, context: languages.FoldingContext, token: CancellationToken): Promise<languages.FoldingRange[] | undefined>;
	$provideSelectionRanges(handle: number, resource: UriComponents, positions: IPosition[], token: CancellationToken): Promise<languages.SelectionRange[][] | undefined>;
	$prepareCallHierarchy(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<CallHierarchyItem[] | undefined>;
	$provideCallHierarchyIncomingCalls(handle: number, item: CallHierarchyItem, token: CancellationToken): Promise<languages.CallHierarchyIncomingCall[] | undefined>;
	$provideCallHierarchyOutgoingCalls(handle: number, item: CallHierarchyItem, token: CancellationToken): Promise<languages.CallHierarchyOutgoingCall[] | undefined>;
	$prepareTypeHierarchy(handle: number, resource: UriComponents, position: IPosition, token: CancellationToken): Promise<TypeHierarchyItem[] | undefined>;
	$provideTypeHierarchySupertypes(handle: number, item: TypeHierarchyItem, token: CancellationToken): Promise<TypeHierarchyItem[] | undefined>;
	$provideTypeHierarchySubtypes(handle: number, item: TypeHierarchyItem, token: CancellationToken): Promise<TypeHierarchyItem[] | undefined>;
	$provideDocumentOnDropEdits(handle: number, requestId: number, resource: UriComponents, position: IPosition, dataTransfer: DataTransferDTO, token: CancellationToken): Promise<IDocumentDropEditDto[] | undefined>;
	$resolveDocumentOnDropEdit(handle: number, edit: IDocumentDropEditDto, token: CancellationToken): Promise<IDocumentDropEditDto | undefined>;
	$provideMappedEdits(handle: number, document: UriComponents, codeBlocks: ICodeBlockDto[], context: IMappedEditsContextDto, token: CancellationToken): Promise<IWorkspaceEditDto | null>;
}
```

### Quick Open and Telemetry

#### ExtHostQuickOpenShape
Extension host QuickPick implementation.

```typescript
export interface ExtHostQuickOpenShape {
	$onItemSelected(handle: number): void;
	$validateInput(input: string): Promise<string | { content: string; severity: Severity } | null | undefined>;
	$onDidChangeActive(handle: number, handles: number[]): void;
	$onDidChangeSelection(handle: number, handles: number[]): void;
	$onDidAccept(handle: number): void;
	$onDidChangeValue(handle: number, value: string): void;
	$onDidTriggerButton(handle: number, button: IQuickInputButton): void;
	$onDidTriggerItemButton(handle: number, itemHandle: number, button: IQuickInputButton): void;
	$onDidHide(handle: number): void;
}
```

#### ExtHostTelemetryShape
Extension host telemetry collection.

```typescript
export interface ExtHostTelemetryShape {
	$initializeTelemetryLevel(level: TelemetryLevel, productConfig: { usage: boolean; error: boolean; crash: boolean }, supportsTelemetry: boolean): void;
	$onDidChangeTelemetryLevel(level: TelemetryLevel): void;
}
```

### Terminal

#### ExtHostTerminalServiceShape
Extension host terminal management.

```typescript
export interface ExtHostTerminalServiceShape {
	$acceptActiveTerminalChanged(id: string | null): void;
	$acceptTerminalProcessData(id: string, data: string): void;
	$acceptTerminalDimensions(id: string, cols: number, rows: number): void;
	$acceptTerminalMaximumDimensions(id: string, cols: number, rows: number): void;
	$acceptTerminalTitleChange(id: string, name: string): void;
	$acceptTerminalClosed(id: string, exitCode: number | undefined): void;
	$acceptTerminalOpened(id: string, extHostTerminalId: string | undefined, name: string, shellLaunchConfig: IShellLaunchConfigDto): void;
	$acceptTerminalProcessId(id: string, processId: number): void;
	$acceptTerminalProcessExit(id: string, exitCode: number | undefined): void;
	$acceptTerminalInteraction(id: string): void;
	$acceptTerminalSelection(id: string, selection: string | undefined): void;

	$createContributedProfileTerminal(id: string, options: ICreateContributedTerminalProfileOptions): Promise<void>;
	$provideTerminalProfile(id: string, cancellationToken: CancellationToken): Promise<ITerminalProfile | undefined>;
	$acceptTerminalShellLaunchConfigChange(id: string, shellLaunchConfig: IShellLaunchConfigDto): void;

	$provideTerminalQuickFixes(id: string, terminalCommand: string, lines: string[], anchor: { startLine: number; endLine: number }, cancellationToken: CancellationToken): Promise<ITerminalQuickFixOpener[]>;

	$provideTerminalCompletions(id: string, context: ITerminalCompletionContextDto, token: CancellationToken): Promise<ITerminalCompletionItemDto[] | undefined>;
}
```

### Source Control

#### ExtHostSCMShape
Extension host SCM provider implementation.

```typescript
export interface ExtHostSCMShape {
	$provideOriginalResource(sourceControlHandle: number, uri: UriComponents, token: CancellationToken): Promise<UriComponents | null>;
	$onInputBoxValueChange(sourceControlHandle: number, value: string): Promise<void>;
	$executeResourceCommand(sourceControlHandle: number, groupHandle: number, handle: number, preserveFocus: boolean): Promise<void>;
	$validateInput(sourceControlHandle: number, value: string, cursorPosition: number): Promise<[string, number] | undefined>;
	$setSelectedSourceControls(selectedSourceControlHandles: number[]): Promise<void>;

	$provideHistoryItems(sourceControlHandle: number, historyItemGroupId: string, options: any): Promise<SCMHistoryItem[] | undefined>;
	$provideHistoryItemSummary(sourceControlHandle: number, historyItemId: string, historyItemParentId: string | undefined): Promise<SCMHistoryItem | undefined>;
	$provideHistoryItemChanges(sourceControlHandle: number, historyItemId: string, historyItemParentId: string | undefined): Promise<SCMHistoryItemChange[] | undefined>;
	$resolveHistoryItemRefsCommonAncestor(sourceControlHandle: number, historyItemRefs: string[]): Promise<string | undefined>;
}
```

### Tasks and Debugging

#### ExtHostTaskShape
Extension host task provider implementation.

```typescript
export interface ExtHostTaskShape {
	$provideTasks(handle: number, validTypes: { [key: string]: boolean }): Promise<tasks.TaskSetDto>;
	$resolveTask(handle: number, task: tasks.TaskDto): Promise<tasks.TaskDto | undefined>;
	$resolveVariables(workspaceFolder: UriComponents | undefined, toResolve: { process?: { name: string; cwd?: string; path?: string }; variables: string[] }): Promise<{ process?: string; variables: { [key: string]: string } }>;
	$jsonTasksSupported(): Promise<boolean>;
	$findExecutable(command: string, cwd?: string, paths?: string[]): Promise<string | undefined>;
}
```

#### ExtHostDebugServiceShape
Extension host debug adapter implementation.

```typescript
export interface ExtHostDebugServiceShape {
	$provideDebugConfigurations(handle: number, folderUri: UriComponents | undefined, token: CancellationToken): Promise<IConfig[]>;
	$resolveDebugConfiguration(handle: number, folderUri: UriComponents | undefined, debugConfiguration: IConfig, token: CancellationToken): Promise<IConfig | null | undefined>;
	$resolveDebugConfigurationWithSubstitutedVariables(handle: number, folderUri: UriComponents | undefined, debugConfiguration: IConfig, token: CancellationToken): Promise<IConfig | null | undefined>;
	$provideDebugAdapter(handle: number, session: IDebugSessionDto): Promise<IAdapterDescriptor>;
	$acceptDebugSessionStarted(session: IDebugSessionDto): void;
	$acceptDebugSessionTerminated(session: IDebugSessionDto): void;
	$acceptDebugSessionActiveChanged(session: IDebugSessionDto | undefined): void;
	$acceptDebugSessionCustomEvent(session: IDebugSessionDto, event: any): void;

	$provideDebugVisualization(handle: number, session: IDebugSessionDto, variable: DebugVisualization, token: CancellationToken): Promise<{ treeId: string } | undefined>;
	$releaseDebugVisualization(handle: number, treeId: string): Promise<void>;
	$editDebugVisualization(handle: number, treeId: string): Promise<void>;
	$provideDebugVisualizationTreeItem(handle: number, treeId: string, item: string): Promise<IDebugVisualizationTreeItem | undefined>;
	$provideDebugVisualizationTreeItems(handle: number, treeId: string, item: string | undefined): Promise<IDebugVisualizationTreeItem[]>;
}
```

### Notebook Support

#### ExtHostNotebookShape
Extension host notebook implementation.

```typescript
export interface ExtHostNotebookShape extends ExtHostNotebookDocumentsAndEditorsShape {
	$acceptDocumentAndEditorsDelta(delta: INotebookDocumentsAndEditorsDelta): void;
}
```

#### ExtHostNotebookKernelsShape
Extension host notebook kernel implementation.

```typescript
export interface ExtHostNotebookKernelsShape {
	$postMessage(handle: number, editorId: string | undefined, message: any): Promise<boolean>;
	$acceptKernelMessageFromRenderer(handle: number, editorId: string, message: any): void;
	$acceptRendererMessage(handle: number, editorId: string, message: any): void;

	$executeCells(handle: number, uri: UriComponents, cellHandles: number[]): Promise<void>;
	$cancelCells(handle: number, uri: UriComponents, cellHandles: number[]): Promise<void>;
	$acceptKernelMessageFromRenderer(handle: number, editorId: string, message: any): void;

	$provideKernels(handle: number, token: CancellationToken): Promise<INotebookKernelDto2[]>;
	$resolveKernel(handle: number, editorId: string, kernelId: string, token: CancellationToken): Promise<void>;

	$provideVariables(handle: number, requestId: string, notebookUri: UriComponents, parentId: number | undefined, kind: 'named' | 'indexed', start: number, token: CancellationToken): Promise<INotebookVariablesRequestDto>;
}
```

### Testing

#### ExtHostTestingShape
Extension host testing implementation.

```typescript
export interface ExtHostTestingShape {
	$acceptDiff(diff: TestsDiffOp.Serialized[]): void;
	$publishTestResults(results: ISerializedTestResults[]): void;
	$runControllerTests(reqs: IStartControllerTests[], token: CancellationToken): Promise<void>;
	$expandTest(src: TestIdWithSrc, levels: number): Promise<void>;
	$provideFileCoverage(runId: string, taskId: string, token: CancellationToken): Promise<IFileCoverage.Serialized[] | null>;
	$resolveFileCoverage(runId: string, taskId: string, fileIndex: number, token: CancellationToken): Promise<CoverageDetails.Serialized[] | null>;
	$configureRunProfile(controllerId: string, profileId: number): void;
	$refreshTests(controllerId: string, token: CancellationToken): Promise<void>;
	$expandTest(src: TestIdWithSrc, levels: number): Promise<void>;
	$getTestsRelatedToCode(uri: UriComponents, position: IPosition, token: CancellationToken): Promise<string[]>;
}
```

### Tunneling and Network

#### ExtHostTunnelServiceShape
Extension host tunnel provider implementation.

```typescript
export interface ExtHostTunnelServiceShape {
	$forwardPort(tunnelOptions: TunnelOptions, tunnelCreationOptions: TunnelCreationOptions): Promise<TunnelDto | undefined>;
	$closeTunnel(remote: { host: string; port: number }, silent?: boolean): Promise<void>;
	$onDidTunnelsChange(): Promise<void>;
	$registerCandidateFinder(enable: boolean): Promise<void>;
	$findCandidatePorts(): Promise<CandidatePort[]>;
	$setCandidateFilter(): Promise<void>;
	$setCandidatePortSource(source: CandidatePortSource): Promise<void>;
	$applyCandidateFilter(candidates: CandidatePort[]): Promise<CandidatePort[]>;
}
```

### Timeline

#### ExtHostTimelineShape
Extension host timeline provider implementation.

```typescript
export interface ExtHostTimelineShape {
	$getTimeline(id: string, uri: UriComponents, options: TimelineOptions, token: CancellationToken): Promise<Timeline | undefined>;
}
```

### Theming and Localization

#### ExtHostThemingShape
Extension host color theme support.

```typescript
export interface ExtHostThemingShape {
	$onColorThemeChange(type: string): void;
}
```

#### ExtHostLocalizationShape
Extension host localization support.

```typescript
export interface ExtHostLocalizationShape {
	$fetchBundleContents(bundleUri: UriComponents): Promise<string>;
}
```

### Data Channels and MCP

#### ExtHostDataChannelsShape
Extension host data channel support for streaming communication.

```typescript
export interface ExtHostDataChannelsShape {
	$handleDataChannelOpen(id: string): void;
	$handleDataChannelClose(id: string): void;
	$handleDataChannelData(id: string, data: VSBuffer): void;
}
```

#### ExtHostMcpShape
Extension host MCP (Model Context Protocol) implementation.

```typescript
export interface ExtHostMcpShape {
	$onDidChangeConnections(added: McpServerDefinition[], removed: string[]): void;
	$onDidChangeConnectionState(serverName: string, state: McpConnectionState): void;
	$onDidChangeCollections(serverName: string, added: McpCollectionDefinition[], removed: string[]): void;
	$provideTools(handle: number): Promise<IToolData[]>;
	$invokeTool(handle: number, toolName: string, parameters: any, token: CancellationToken): Promise<IToolResult>;
}
```

## Data Transfer Objects (DTOs)

Data Transfer Objects define the serializable structures used for communication between processes.

### Core Infrastructure DTOs

#### IWorkspaceData
Workspace configuration data.

```typescript
export interface IWorkspaceData extends IStaticWorkspaceData {
	folders: { uri: UriComponents; name: string; index: number }[];
}
```

#### IConfigurationInitData
Configuration initialization data.

```typescript
export interface IConfigurationInitData extends IConfigurationData {
	configurationScopes: [string, ConfigurationScope | undefined][];
}
```

### Document Filter DTOs

#### IDocumentFilterDto
Document filtering criteria for provider registration.

```typescript
export interface IDocumentFilterDto {
	$serialized: true;
	language?: string;
	scheme?: string;
	pattern?: string | IRelativePattern;
	exclusive?: boolean;
	notebookType?: string;
	isBuiltin?: boolean;
}
```

### Language Configuration DTOs

#### ILanguageConfigurationDto
Complete language configuration.

```typescript
export interface ILanguageConfigurationDto {
	comments?: CommentRule;
	brackets?: CharacterPair[];
	wordPattern?: IRegExpDto;
	indentationRules?: IIndentationRuleDto;
	onEnterRules?: IOnEnterRuleDto[];
	autoClosingPairs?: {
		open: string;
		close: string;
		notIn?: string[];
	}[];
}
```

#### IRegExpDto
Serializable regular expression.

```typescript
export interface IRegExpDto {
	pattern: string;
	flags?: string;
}
```

### Editor Tab DTOs

#### IEditorTabDto
Editor tab representation.

```typescript
export interface IEditorTabDto {
	id: string;
	label: string;
	input: AnyInputDto;
	editorId?: string;
	isActive: boolean;
	isPinned: boolean;
	isPreview: boolean;
	isDirty: boolean;
}
```

#### IEditorTabGroupDto
Editor tab group representation.

```typescript
export interface IEditorTabGroupDto {
	isActive: boolean;
	viewColumn: EditorGroupColumn;
	tabs: IEditorTabDto[];
	groupId: number;
}
```

### Notebook DTOs

#### NotebookDataDto
Complete notebook document data.

```typescript
export interface NotebookDataDto {
	readonly cells: NotebookCellDataDto[];
	readonly metadata: notebookCommon.NotebookDocumentMetadata;
}
```

#### NotebookCellDataDto
Individual notebook cell data.

```typescript
export interface NotebookCellDataDto {
	source: string;
	language: string;
	mime: string | undefined;
	cellKind: notebookCommon.CellKind;
	outputs: NotebookOutputDto[];
	metadata?: notebookCommon.NotebookCellMetadata;
	internalMetadata?: notebookCommon.NotebookCellInternalMetadata;
}
```

#### INotebookKernelDto2
Notebook kernel descriptor.

```typescript
export interface INotebookKernelDto2 {
	id: string;
	notebookType: string;
	extensionId: ExtensionIdentifier;
	extensionLocation: UriComponents;
	label: string;
	detail?: string;
	description?: string;
	kind?: string;
	supportedLanguages?: string[];
	supportsExecutionOrder?: boolean;
	supportsInterrupt?: boolean;
	supportsVariableInspection?: boolean;
	supportsRename?: boolean;
}
```

### Terminal DTOs

#### ITerminalLinkDto
Terminal link representation.

```typescript
export interface ITerminalLinkDto {
	id: number;
	startIndex: number;
	length: number;
	label?: string;
	tooltip?: string;
}
```

#### ITerminalDimensionsDto
Terminal dimensions.

```typescript
export interface ITerminalDimensionsDto {
	columns: number;
	rows: number;
}
```

#### ITerminalCompletionItemDto
Terminal completion item.

```typescript
export interface ITerminalCompletionItemDto {
	label: string;
	detail?: string;
	kind?: string;
	insertText?: string;
	sortText?: string;
	filterText?: string;
	range?: IRange;
	command?: ICommandDto;
}
```

### Language Features DTOs

#### ISuggestDataDto
Completion item data with optimized field names.

```typescript
export interface ISuggestDataDto {
	[ISuggestDataDtoField.label]: string | languages.CompletionItemLabel;
	[ISuggestDataDtoField.kind]?: languages.CompletionItemKind;
	[ISuggestDataDtoField.detail]?: string;
	[ISuggestDataDtoField.documentation]?: string | IMarkdownString;
	[ISuggestDataDtoField.sortText]?: string;
	[ISuggestDataDtoField.filterText]?: string;
	[ISuggestDataDtoField.preselect]?: true;
	[ISuggestDataDtoField.insertText]?: string;
	[ISuggestDataDtoField.insertTextRules]?: languages.CompletionItemInsertTextRule;
	[ISuggestDataDtoField.range]?: IRange | { insert: IRange; replace: IRange };
	[ISuggestDataDtoField.commitCharacters]?: string;
	[ISuggestDataDtoField.additionalTextEdits]?: ISingleEditOperation[];
	[ISuggestDataDtoField.kindModifier]?: languages.CompletionItemTag[];
	[ISuggestDataDtoField.commandIdent]?: string;
	[ISuggestDataDtoField.commandId]?: string;
	[ISuggestDataDtoField.commandArguments]?: any[];
}
```

#### ISignatureHelpDto
Signature help information.

```typescript
export interface ISignatureHelpDto {
	id: CacheId;
	signatures: languages.SignatureInformation[];
	activeSignature: number;
	activeParameter: number;
}
```

### Code Action DTOs

#### ICodeActionDto
Code action/quick fix representation.

```typescript
export interface ICodeActionDto {
	cacheId?: ChainedCacheId;
	title: string;
	edit?: IWorkspaceEditDto;
	diagnostics?: Dto<IMarkerData[]>;
	command?: ICommandDto;
	kind?: string;
	isPreferred?: boolean;
	isAI?: boolean;
	disabled?: string;
	ranges?: IRange[];
}
```

#### ICodeActionProviderMetadataDto
Code action provider metadata.

```typescript
export interface ICodeActionProviderMetadataDto {
	readonly providedKinds?: readonly string[];
	readonly documentation?: ReadonlyArray<{ readonly kind: string; readonly command: ICommandDto }>;
}
```

### Workspace Edit DTOs

#### IWorkspaceEditDto
Multi-file edit operation.

```typescript
export interface IWorkspaceEditDto {
	edits: Array<IWorkspaceFileEditDto | IWorkspaceTextEditDto | IWorkspaceCellEditDto>;
}
```

### SCM DTOs

#### SCMHistoryItemDto
Source control history item.

```typescript
export interface SCMHistoryItemDto {
	readonly id: string;
	readonly parentIds: string[];
	readonly message: string;
	readonly author?: string;
	readonly icon?: UriComponents | ThemeIcon;
	readonly timestamp?: number;
	readonly statistics?: { insertions: number; deletions: number };
	readonly labels?: string[];
}
```

### Debug DTOs

#### IBreakpointDto
Debugger breakpoint representation.

```typescript
export interface IBreakpointDto {
	type: 'source' | 'function' | 'data';
	id?: string;
	enabled: boolean;
	condition?: string;
	hitCondition?: string;
	logMessage?: string;
	mode?: string;
}
```

#### IDebugSessionFullDto
Complete debug session information.

```typescript
export interface IDebugSessionFullDto {
	id: string;
	type: string;
	name: string;
	folderUri: UriComponents | undefined;
	factoryId: string | undefined;
	configuration: IDebugConfiguration;
	state: string;
	root: boolean;
	compact: boolean;
	saveBeforeRestart: boolean;
	suppressDebugStatusbar?: boolean;
	suppressDebugToolbar?: boolean;
	suppressDebugView?: boolean;
	lifecycleManagedByParent?: boolean;
	autoExpandLazyVariables?: boolean;
	parentSession?: { id: string; name: string };
}
```

### Chat and AI DTOs

#### IExtensionChatAgentMetadata
Chat agent metadata for extensions.

```typescript
export interface IExtensionChatAgentMetadata extends Dto<IChatAgentMetadata> {
	hasSlashCommands?: boolean;
	hasFollowups?: boolean;
	isSecondary?: boolean;
}
```

#### IDocumentContextItemDto
Document context for AI operations.

```typescript
export interface IDocumentContextItemDto {
	readonly uri: UriComponents;
	readonly version: number;
	readonly ranges: IRange[];
}
```

### Quick Input DTOs

#### TransferQuickPickItem
QuickPick item representation.

```typescript
export interface TransferQuickPickItem {
	handle: number;
	type?: 'item';
	label: string;
	iconPath?: { light?: URI; dark: URI };
	iconClass?: string;
	description?: string;
	detail?: string;
	picked?: boolean;
	alwaysShow?: boolean;
	buttons?: TransferQuickInputButton[];
}
```

#### TransferQuickPick
QuickPick configuration.

```typescript
export interface TransferQuickPick extends BaseTransferQuickInput {
	type?: 'quickPick';
	value?: string;
	placeholder?: string;
	buttons?: TransferQuickInputButton[];
	items?: TransferQuickPickItemOrSeparator[];
	activeItems?: number[];
	selectedItems?: number[];
	canSelectMany?: boolean;
	ignoreFocusOut?: boolean;
	matchOnDescription?: boolean;
	matchOnDetail?: boolean;
	sortByLabel?: boolean;
}
```

### File System DTOs

#### IFileChangeDto
File system change event.

```typescript
export interface IFileChangeDto {
	readonly type: files.FileChangeType;
	readonly resource: UriComponents;
}
```

#### DataTransferDTO
Data transfer for drag and drop operations.

```typescript
export interface DataTransferDTO {
	items: Array<readonly [/* type */string, DataTransferItemDTO]>;
}
```

#### DataTransferItemDTO
Individual data transfer item.

```typescript
export interface DataTransferItemDTO {
	id: string;
	readonly asString: string;
	readonly fileData: IDataTransferFileDTO | undefined;
	readonly uriListData?: ReadonlyArray<string | UriComponents>;
}
```

## Type Definitions

### Core Types

#### Proxied Type
Transforms method signatures for RPC calls.

```typescript
type Proxied<T> = {
	[K in keyof T]: T[K] extends (...args: infer A) => infer R
		? (...args: { [K in keyof A]: Dto<A[K]> }) => Promise<Dto<Awaited<R>>>
		: never
};
```

#### Dto Type
Ensures only serializable data crosses process boundaries.

```typescript
type Dto<T> = T extends { toJSON(): infer U }
	? U
	: T extends VSBuffer
	? T
	: T extends CancellationToken
	? T
	: T extends Function
	? never
	: T extends object
	? { [k in keyof T]: Dto<T[k]> }
	: T;
```

### Cache Types

```typescript
export type CacheId = number;
export type ChainedCacheId = [CacheId, CacheId];

type CachedSessionItem<T> = T & { cacheId?: ChainedCacheId };
type CachedSession<T> = T & { cacheId?: CacheId };
```

## Enums and Constants

### Message Types

#### MessageType
RPC message types.

```typescript
const enum MessageType {
	RequestJSONArgs = 1,
	RequestJSONArgsWithCancellation = 2,
	RequestMixedArgs = 3,
	RequestMixedArgsWithCancellation = 4,
	Acknowledged = 5,
	Cancel = 6,
	ReplyOKEmpty = 7,
	ReplyOKVSBuffer = 8,
	ReplyOKJSON = 9,
	ReplyOKJSONWithBuffers = 10,
	ReplyErrError = 11,
	ReplyErrEmpty = 12
}
```

#### ArgType
Argument serialization types.

```typescript
const enum ArgType {
	String = 1,
	VSBuffer = 2,
	SerializableObjectWithBuffers = 3,
	Undefined = 4
}
```

#### RequestInitiator
Request origin indicator.

```typescript
const enum RequestInitiator {
	LocalSide = 0,
	OtherSide = 1
}
```

#### ResponsiveState
Extension host responsiveness state.

```typescript
const enum ResponsiveState {
	Responsive = 0,
	Unresponsive = 1
}
```

### Tab Input Types

#### TabInputKind
Types of editor tab inputs.

```typescript
export const enum TabInputKind {
	UnknownInput,
	TextInput,
	TextDiffInput,
	TextMergeInput,
	NotebookInput,
	NotebookDiffInput,
	CustomEditorInput,
	WebviewEditorInput,
	TerminalEditorInput,
	InteractiveEditorInput,
	ChatEditorInput,
	MultiDiffEditorInput
}
```

### Editor Types

#### TextEditorRevealType
Text editor reveal behaviors.

```typescript
export enum TextEditorRevealType {
	Default = 0,
	InCenter = 1,
	InCenterIfOutsideViewport = 2,
	AtTop = 3
}
```

#### WebviewEditorCapabilities
Webview editor capabilities.

```typescript
export enum WebviewEditorCapabilities {
	Editable,
	SupportsHotExit,
}
```

### Notebook Types

#### CellOutputKind
Notebook cell output types.

```typescript
export enum CellOutputKind {
	Text = 1,
	Error = 2,
	Rich = 3
}
```

#### NotebookEditorRevealType
Notebook editor reveal behaviors.

```typescript
export enum NotebookEditorRevealType {
	Default = 0,
	InCenter = 1,
	InCenterIfOutsideViewport = 2,
	AtTop = 3
}
```

### Testing Types

#### ExtHostTestingResource
Testing resource types.

```typescript
export const enum ExtHostTestingResource {
	Workspace,
	TextDocument
}
```

### Performance Optimization

#### ISuggestDataDtoField
Optimized field names for completion data.

```typescript
export const enum ISuggestDataDtoField {
	label = 'a',
	kind = 'b',
	detail = 'c',
	documentation = 'd',
	sortText = 'e',
	filterText = 'f',
	preselect = 'g',
	insertText = 'h',
	insertTextRules = 'i',
	range = 'j',
	commitCharacters = 'k',
	additionalTextEdits = 'l',
	kindModifier = 'm',
	commandIdent = 'n',
	commandId = 'o',
	commandArguments = 'p',
}
```

### WebView Message Types

#### WebviewMessageArrayBufferViewType
ArrayBuffer view types for webview messages.

```typescript
export const enum WebviewMessageArrayBufferViewType {
	Int8Array = 1,
	Uint8Array = 2,
	Uint8ClampedArray = 3,
	Int16Array = 4,
	Uint16Array = 5,
	Int32Array = 6,
	Uint32Array = 7,
	Float32Array = 8,
	Float64Array = 9,
	BigInt64Array = 10,
	BigUint64Array = 11,
}
```

### Constants

#### MarshalledId Enum
Complete list of marshalled object types.

```typescript
export const enum MarshalledId {
	Uri = 1,
	Regexp = 2,
	ScmResource = 3,
	ScmResourceGroup = 4,
	ScmProvider = 5,
	CommentController = 6,
	CommentThread = 7,
	CommentThreadInstance = 8,
	CommentThreadReply = 9,
	CommentNode = 10,
	CommentThreadNode = 11,
	TimelineActionContext = 12,
	NotebookCellActionContext = 13,
	NotebookActionContext = 14,
	TerminalContext = 15,
	TestItemContext = 16,
	Date = 17,
	TestMessageMenuArgs = 18,
	ChatViewContext = 19,
	LanguageModelToolResult = 20,
	LanguageModelTextPart = 21,
	LanguageModelThinkingPart = 22,
	LanguageModelPromptTsxPart = 23,
	LanguageModelDataPart = 24,
	ChatSessionContext = 25,
	ChatResponsePullRequestPart = 26
}
```

#### Special Buffer References

```typescript
const refSymbolName = '$$ref$$';
const undefinedRef = { [refSymbolName]: -1 };
```

#### RPC Protocol Symbols

```typescript
const _RPCProtocolSymbol = Symbol.for('rpcProtocol');
const _RPCProxySymbol = Symbol.for('rpcProxy');
```

#### Performance Constants

```typescript
const UNRESPONSIVE_TIME = 3 * 1000;        // 3 seconds
const DEFAULT_REQUEST_TIMEOUT = 60 * 1000;  // 60 seconds
const BATCH_DELAY = 100;                    // 100ms batching delay
```

## Usage Examples

### Basic RPC Communication

```typescript
// Extension Host Side
class ExtHostExample implements ExtHostExampleShape {
	async $doSomething(param: string): Promise<string> {
		// Implementation
		return `processed: ${param}`;
	}
}

// Main Thread Side
interface MainThreadExampleShape {
	$callExtension(data: string): Promise<string>;
}

// Usage
const proxy = rpcProtocol.getProxy(ExtHostExampleIdentifier);
const result = await proxy.$doSomething('hello');
```

### Language Feature Provider

```typescript
// Register completion provider
const completionProvider: languages.CompletionItemProvider = {
	provideCompletionItems(document, position, token, context) {
		return {
			suggestions: [{
				label: 'example',
				kind: languages.CompletionItemKind.Function,
				insertText: 'example()',
				range: new Range(position, position)
			}]
		};
	}
};

languages.registerCompletionItemProvider('typescript', completionProvider);
```

### Custom Editor Integration

```typescript
// Register custom editor
const customEditorProvider: CustomTextEditorProvider = {
	resolveCustomTextEditor(document, webviewPanel, token) {
		webviewPanel.webview.html = generateHtml(document.getText());
		
		webviewPanel.webview.onDidReceiveMessage(e => {
			switch (e.type) {
				case 'edit':
					this.updateDocument(document, e.edit);
					break;
			}
		});
	}
};

window.registerCustomEditorProvider('myExtension.customEditor', customEditorProvider);
```

### Authentication Provider

```typescript
const authProvider: AuthenticationProvider = {
	async createSession(scopes: string[]) {
		// Perform OAuth flow
		const token = await performOAuthFlow(scopes);
		return {
			id: generateId(),
			accessToken: token,
			account: { label: 'User', id: 'user@example.com' },
			scopes
		};
	},
	
	async removeSession(sessionId: string) {
		// Revoke token
		await revokeToken(sessionId);
	},
	
	async getSessions(scopes?: string[]) {
		// Return existing sessions
		return this.sessionStorage.getSessions(scopes);
	}
};

authentication.registerAuthenticationProvider('myProvider', 'My Auth', authProvider);
```

## Usage Notes

### Method Naming Convention

- **$-prefixed methods**: RPC methods that cross process boundaries
- **Regular methods**: Local methods within the same process
- **Private methods**: Implementation details, prefixed with underscore

### Type Safety

- Use `Dto<T>` for all data crossing process boundaries
- Use `Proxied<T>` for remote service interfaces
- All async operations return Promises
- CancellationToken is automatically handled

### Performance Considerations

- Batch related operations when possible
- Use appropriate data types (avoid complex object graphs)
- Implement cancellation for long-running operations
- Handle errors gracefully (network issues, process crashes)

### Memory Management

- Dispose of RPC protocol instances to prevent memory leaks
- Clean up event listeners and subscriptions
- Use weak references where appropriate
- Implement proper resource cleanup in extension host services

This comprehensive API reference covers all interfaces, types, and patterns used in VS Code's extension host protocol, providing developers with the complete information needed to build extensions that integrate deeply with VS Code's architecture.