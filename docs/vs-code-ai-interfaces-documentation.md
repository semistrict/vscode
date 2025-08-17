# VS Code AI & Language Model Interfaces Documentation

This document provides comprehensive documentation for VS Code's AI, language model, chat, and MCP-related interfaces extracted from `/Users/ramon/src/vscode/src/vs/workbench/api/common/extHost.protocol.ts`. These interfaces represent the newest RPC communication protocols between the main thread and extension host for AI features.

## Table of Contents

1. [Chat Agent Interfaces](#chat-agent-interfaces)
2. [Language Model Interfaces](#language-model-interfaces)
3. [Embedding Interfaces](#embedding-interfaces)
4. [Speech Interfaces](#speech-interfaces)
5. [Language Model Tools](#language-model-tools)
6. [Code Mapper Interfaces](#code-mapper-interfaces)
7. [MCP (Model Context Protocol) Interfaces](#mcp-model-context-protocol-interfaces)
8. [Chat Sessions](#chat-sessions)
9. [Chat Output Renderer](#chat-output-renderer)
10. [AI Embedding Vector](#ai-embedding-vector)
11. [Chat Status](#chat-status)
12. [Data Transfer Objects](#data-transfer-objects)

---

## Chat Agent Interfaces

### IChatAgentProgressShape

Base interface for handling chat progress updates and anchor resolution.

```typescript
export interface IChatAgentProgressShape {
    $handleProgressChunk(requestId: string, chunks: (IChatProgressDto | [IChatProgressDto, number])[]): Promise<void>;
    $handleAnchorResolve(requestId: string, handle: string, anchor: Dto<IChatContentInlineReference>): void;
}
```

**Methods:**
- `$handleProgressChunk`: Handles streaming progress updates for a chat request
- `$handleAnchorResolve`: Resolves inline content references within chat responses

### MainThreadChatAgentsShape2

Main thread interface for managing chat agents and their capabilities.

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

**Purpose:** Manages chat agent registration, participant detection, file providers, and completions.

**Key Methods:**
- `$registerAgent`: Registers a new chat agent with metadata and dynamic properties
- `$registerChatParticipantDetectionProvider`: Enables detection of chat participants
- `$registerRelatedFilesProvider`: Provides context-aware file suggestions
- `$registerAgentCompletionsProvider`: Handles auto-completion for agent commands
- `$transferActiveChatSession`: Transfers chat session between workspaces

### ExtHostChatAgentsShape2

Extension host interface for chat agent implementations.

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

**Purpose:** Implements chat agent behavior on the extension host side.

**Key Methods:**
- `$invokeAgent`: Main method for handling chat requests
- `$provideFollowups`: Suggests follow-up questions/actions
- `$acceptFeedback`: Handles user feedback (thumbs up/down)
- `$detectChatParticipant`: Determines appropriate chat participant for request
- `$provideRelatedFiles`: Suggests relevant files for context

### Supporting Types

```typescript
export interface IExtensionChatAgentMetadata extends Dto<IChatAgentMetadata> {
    hasFollowups?: boolean;
}

export interface IDynamicChatAgentProps {
    name: string;
    publisherName: string;
    description?: string;
    fullName?: string;
}

export interface IChatParticipantMetadata {
    participant: string;
    command?: string;
    disambiguation: { category: string; description: string; examples: string[] }[];
}

export interface IChatParticipantDetectionResult {
    participant: string;
    command?: string;
}

export interface IChatAgentCompletionItem {
    id: string;
    fullName?: string;
    icon?: string;
    insertText?: string;
    label: string | languages.CompletionItemLabel;
    value: IChatRequestVariableValueDto;
    detail?: string;
    documentation?: string | IMarkdownString;
    command?: ICommandDto;
}
```

---

## Language Model Interfaces

### MainThreadLanguageModelsShape

Main thread interface for language model provider management.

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

**Purpose:** Manages language model providers and handles chat requests.

**Key Methods:**
- `$registerLanguageModelProvider`: Registers a new language model provider
- `$tryStartChatRequest`: Initiates a chat request with a specific model
- `$reportResponsePart`: Streams response chunks back to the main thread
- `$selectChatModels`: Selects available models based on criteria
- `$countTokens`: Counts tokens for input text or messages

### ExtHostLanguageModelsShape

Extension host interface for language model implementations.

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

**Purpose:** Implements language model functionality on the extension host side.

---

## Embedding Interfaces

### MainThreadEmbeddingsShape

Main thread interface for embedding providers.

```typescript
export interface MainThreadEmbeddingsShape extends IDisposable {
    $registerEmbeddingProvider(handle: number, identifier: string): void;
    $unregisterEmbeddingProvider(handle: number): void;
    $computeEmbeddings(embeddingsModel: string, input: string[], token: CancellationToken): Promise<({ values: number[] }[])>;
}
```

**Purpose:** Manages embedding providers and computes text embeddings.

### ExtHostEmbeddingsShape

Extension host interface for embedding implementations.

```typescript
export interface ExtHostEmbeddingsShape {
    $provideEmbeddings(handle: number, input: string[], token: CancellationToken): Promise<{ values: number[] }[]>;
    $acceptEmbeddingModels(models: string[]): void;
}
```

**Purpose:** Provides embedding computation on the extension host side.

---

## Speech Interfaces

### MainThreadSpeechShape

Main thread interface for speech providers.

```typescript
export interface MainThreadSpeechShape extends IDisposable {
    $registerProvider(handle: number, identifier: string, metadata: ISpeechProviderMetadata): void;
    $unregisterProvider(handle: number): void;
    $emitSpeechToTextEvent(session: number, event: ISpeechToTextEvent): void;
    $emitTextToSpeechEvent(session: number, event: ITextToSpeechEvent): void;
    $emitKeywordRecognitionEvent(session: number, event: IKeywordRecognitionEvent): void;
}
```

**Purpose:** Manages speech providers and emits speech-related events.

### ExtHostSpeechShape

Extension host interface for speech implementations.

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

**Purpose:** Implements speech-to-text, text-to-speech, and keyword recognition functionality.

---

## Language Model Tools

### MainThreadLanguageModelToolsShape

Main thread interface for language model tools (formerly chat skills).

```typescript
export interface MainThreadLanguageModelToolsShape extends IDisposable {
    $getTools(): Promise<Dto<IToolDataDto>[]>;
    $acceptToolProgress(callId: string, progress: IToolProgressStep): void;
    $invokeTool(dto: IToolInvocation, token?: CancellationToken): Promise<Dto<IToolResult> | SerializableObjectWithBuffers<Dto<IToolResult>>>;
    $countTokensForInvocation(callId: string, input: string, token: CancellationToken): Promise<number>;
    $registerTool(id: string): void;
    $unregisterTool(name: string): void;
}
```

**Purpose:** Manages tools that language models can invoke during conversations.

### ExtHostLanguageModelToolsShape

Extension host interface for tool implementations.

```typescript
export interface ExtHostLanguageModelToolsShape {
    $onDidChangeTools(tools: IToolDataDto[]): void;
    $invokeTool(dto: IToolInvocation, token: CancellationToken): Promise<Dto<IToolResult> | SerializableObjectWithBuffers<Dto<IToolResult>>>;
    $countTokensForInvocation(callId: string, input: string, token: CancellationToken): Promise<number>;
    $prepareToolInvocation(toolId: string, context: IToolInvocationPreparationContext, token: CancellationToken): Promise<IPreparedToolInvocation | undefined>;
}
```

### IToolDataDto

Data transfer object for tool definitions.

```typescript
export interface IToolDataDto {
    id: string;
    toolReferenceName?: string;
    tags?: string[];
    displayName: string;
    userDescription?: string;
    modelDescription: string;
    source: Dto<ToolDataSource>;
    inputSchema?: IJSONSchema;
}
```

**Purpose:** Defines tool metadata including schemas and descriptions for language models.

---

## Code Mapper Interfaces

### MainThreadCodeMapperShape

Main thread interface for code mapping providers.

```typescript
export interface MainThreadCodeMapperShape extends IDisposable {
    $registerCodeMapperProvider(handle: number, displayName: string): void;
    $unregisterCodeMapperProvider(handle: number): void;
    $handleProgress(requestId: string, data: ICodeMapperProgressDto): Promise<void>;
}
```

**Purpose:** Manages code mapping providers that can transform or analyze code.

### ExtHostCodeMapperShape

Extension host interface for code mapper implementations.

```typescript
export interface ExtHostCodeMapperShape {
    $mapCode(handle: number, request: ICodeMapperRequestDto, token: CancellationToken): Promise<ICodeMapperResult | null | undefined>;
}
```

### Supporting Types

```typescript
export interface ICodeMapperTextEdit {
    uri: URI;
    edits: languages.TextEdit[];
}

export interface ICodeMapperNotebookEditDto {
    uri: URI;
    edits: ICellEditOperationDto[];
}

export type ICodeMapperProgressDto = Dto<ICodeMapperTextEdit> | Dto<ICodeMapperNotebookEditDto>;

export interface ICodeMapperRequestDto extends Dto<ICodeMapperRequest> {
    requestId: string;
}
```

---

## MCP (Model Context Protocol) Interfaces

### ExtHostMcpShape

Extension host interface for MCP server management.

```typescript
export interface ExtHostMcpShape {
    $resolveMcpLaunch(collectionId: string, label: string): Promise<McpServerLaunch.Serialized | undefined>;
    $startMcp(id: number, launch: McpServerLaunch.Serialized): void;
    $stopMcp(id: number): void;
    $sendMessage(id: number, message: string): void;
    $waitForInitialCollectionProviders(): Promise<void>;
}
```

**Purpose:** Manages MCP server lifecycle and communication on the extension host side.

### MainThreadMcpShape

Main thread interface for MCP communication.

```typescript
export interface MainThreadMcpShape {
    $onDidChangeState(id: number, state: McpConnectionState): void;
    $onDidPublishLog(id: number, level: LogLevel, log: string): void;
    $onDidReceiveMessage(id: number, message: string): void;
    $upsertMcpCollection(collection: McpCollectionDefinition.FromExtHost, servers: McpServerDefinition.Serialized[]): void;
    $deleteMcpCollection(collectionId: string): void;
    $getTokenFromServerMetadata(id: number, authorizationServer: UriComponents, serverMetadata: IAuthorizationServerMetadata, resourceMetadata: IAuthorizationProtectedResourceMetadata | undefined): Promise<string | undefined>;
}
```

**Purpose:** Handles MCP server state changes, logging, and message routing.

**Usage Example:**
```typescript
// Extension starting an MCP server
await extHost.$startMcp(serverId, {
    type: 'stdio',
    command: 'mcp-server',
    args: ['--config', 'config.json']
});
```

---

## Chat Sessions

### MainThreadChatSessionsShape

Main thread interface for chat session management.

```typescript
export interface MainThreadChatSessionsShape extends IDisposable {
    $registerChatSessionItemProvider(handle: number, chatSessionType: string): void;
    $unregisterChatSessionItemProvider(handle: number): void;
    $onDidChangeChatSessionItems(handle: number): void;
    $registerChatSessionContentProvider(handle: number, chatSessionType: string): void;
    $unregisterChatSessionContentProvider(handle: number): void;
    $handleProgressChunk(handle: number, sessionId: string, requestId: string, chunks: (IChatProgressDto | [IChatProgressDto, number])[]): Promise<void>;
    $handleAnchorResolve(handle: number, sessionId: string, requestId: string, requestHandle: string, anchor: Dto<IChatContentInlineReference>): void;
    $handleProgressComplete(handle: number, sessionId: string, requestId: string): void;
    $showChatSession(chatSessionType: string, sessionId: string, position: EditorGroupColumn | undefined): Promise<void>;
}
```

### ExtHostChatSessionsShape

Extension host interface for chat session implementations.

```typescript
export interface ExtHostChatSessionsShape {
    $provideChatSessionItems(providerHandle: number, token: CancellationToken): Promise<Dto<IChatSessionItem>[]>;
    $provideChatSessionContent(providerHandle: number, sessionId: string, token: CancellationToken): Promise<ChatSessionDto>;
    $interruptChatSessionActiveResponse(providerHandle: number, sessionId: string, requestId: string): Promise<void>;
    $disposeChatSessionContent(providerHandle: number, sessionId: string): Promise<void>;
    $invokeChatSessionRequestHandler(providerHandle: number, id: string, request: IChatAgentRequest, history: any[], token: CancellationToken): Promise<IChatAgentResult>;
}
```

### Supporting Types

```typescript
export interface ChatSessionDto {
    id: string;
    history: Array<IChatSessionHistoryItemDto>;
    hasActiveResponseCallback: boolean;
    hasRequestHandler: boolean;
}

export type IChatSessionHistoryItemDto = 
    | { type: 'request'; prompt: string } 
    | { type: 'response'; parts: IChatProgressDto[] };
```

---

## Chat Output Renderer

### MainThreadChatOutputRendererShape

Main thread interface for custom chat output renderers.

```typescript
export interface MainThreadChatOutputRendererShape extends IDisposable {
    $registerChatOutputRenderer(viewType: string, extensionId: ExtensionIdentifier, extensionLocation: UriComponents): void;
    $unregisterChatOutputRenderer(viewType: string): void;
}
```

### ExtHostChatOutputRendererShape

Extension host interface for output renderer implementations.

```typescript
export interface ExtHostChatOutputRendererShape {
    $renderChatOutput(viewType: string, mime: string, valueData: VSBuffer, webviewHandle: string, token: CancellationToken): Promise<void>;
}
```

**Purpose:** Enables custom rendering of chat output content with specific MIME types.

---

## AI Embedding Vector

### ExtHostAiEmbeddingVectorShape

Extension host interface for AI embedding vector providers.

```typescript
export interface ExtHostAiEmbeddingVectorShape {
    $provideAiEmbeddingVector(handle: number, strings: string[], token: CancellationToken): Promise<number[][]>;
}
```

### MainThreadAiEmbeddingVectorShape

Main thread interface for embedding vector management.

```typescript
export interface MainThreadAiEmbeddingVectorShape {
    $registerAiEmbeddingVectorProvider(model: string, handle: number): void;
    $unregisterAiEmbeddingVectorProvider(handle: number): void;
}
```

**Purpose:** Provides vector embeddings for AI applications like semantic search.

---

## Chat Status

### MainThreadChatStatusShape

Main thread interface for chat status management.

```typescript
export interface MainThreadChatStatusShape {
    $setEntry(id: string, entry: ChatStatusItemDto): void;
    $disposeEntry(id: string): void;
}
```

### ChatStatusItemDto

Data transfer object for chat status items.

```typescript
export type ChatStatusItemDto = {
    id: string;
    title: string | { label: string; link: string };
    description: string;
    detail: string | undefined;
};
```

**Purpose:** Manages status indicators and information displayed in chat interfaces.

---

## Data Transfer Objects

### Core Chat DTOs

```typescript
export type IChatProgressDto =
    | Dto<Exclude<IChatProgress, IChatTask | IChatNotebookEdit>>
    | IChatTaskDto
    | IChatNotebookEditDto
    | IChatResponseClearToPreviousToolInvocationDto;

export type IChatContentProgressDto =
    | Dto<Exclude<IChatProgressHistoryResponseContent, IChatTask>>
    | IChatTaskDto;

export type IChatAgentHistoryEntryDto = {
    request: IChatAgentRequest;
    response: ReadonlyArray<IChatContentProgressDto>;
    result: IChatAgentResult;
};

export type IChatRequestVariableValueDto = Dto<IChatRequestVariableValue>;
```

### Notebook Edit DTOs

```typescript
export interface IChatNotebookEditDto {
    uri: UriComponents;
    edits: ICellEditOperationDto[];
    kind: 'notebookEdit';
    done?: boolean;
}

export interface IChatResponseClearToPreviousToolInvocationDto {
    kind: 'clearToPreviousToolInvocation';
    reason: ChatResponseClearToPreviousToolInvocationReason;
}
```

### Chat Editor Input DTO

```typescript
export interface ChatEditorInputDto {
    kind: TabInputKind.ChatEditorInput;
}
```

---

## Proxy Identifiers

The following proxy identifiers are used for RPC communication:

```typescript
// Main Thread Identifiers
MainThreadLanguageModels: 'MainThreadLanguageModels'
MainThreadEmbeddings: 'MainThreadEmbeddings'
MainThreadChatAgents2: 'MainThreadChatAgents2'
MainThreadLanguageModelTools: 'MainThreadChatSkills'
MainThreadSpeech: 'MainThreadSpeechProvider'
MainThreadAiEmbeddingVector: 'MainThreadAiEmbeddingVector'
MainThreadChatStatus: 'MainThreadChatStatus'
MainThreadChatSessions: 'MainThreadChatSessions'
MainThreadChatOutputRenderer: 'MainThreadChatOutputRenderer'
MainThreadMcp: 'MainThreadMcp'

// Extension Host Identifiers
ExtHostChatAgents2: 'ExtHostChatAgents'
ExtHostLanguageModelTools: 'ExtHostChatSkills'
ExtHostChatProvider: 'ExtHostChatProvider'
ExtHostSpeech: 'ExtHostSpeech'
ExtHostEmbeddings: 'ExtHostEmbeddings'
ExtHostAiEmbeddingVector: 'ExtHostAiEmbeddingVector'
ExtHostChatSessions: 'ExtHostChatSessions'
ExtHostChatOutputRenderer: 'ExtHostChatOutputRenderer'
ExtHostMcp: 'ExtHostMcp'
```

---

## Relationships and Architecture

The AI interfaces in VS Code follow a clear architectural pattern:

1. **Main Thread Shapes**: Handle registration, lifecycle management, and coordination
2. **Extension Host Shapes**: Implement the actual functionality and business logic
3. **Data Transfer Objects**: Provide type-safe serialization between processes
4. **Progress Interfaces**: Enable streaming and real-time updates

The interfaces work together to enable:
- **Chat Agents**: Interactive AI assistants with tools and context awareness
- **Language Models**: Core AI model access and token management
- **Embeddings**: Vector similarity and semantic search capabilities
- **Speech**: Voice input/output and keyword recognition
- **MCP**: External AI service integration via Model Context Protocol
- **Tools**: Extensible function calling for language models
- **Sessions**: Persistent and shareable chat conversations

This architecture enables VS Code to provide a comprehensive AI development platform while maintaining performance, security, and extensibility.