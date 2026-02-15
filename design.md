# Design Document: CreatorMind AI

## Overview

CreatorMind AI is a client-side React application that transforms a single content idea into platform-optimized social media content using Google Gemini API. The architecture is entirely frontend-based with no backend server, using browser localStorage for data persistence and direct API calls to Google Gemini from the browser.

### Key Design Decisions

1. **Client-Side Only Architecture**: No backend server reduces complexity, hosting costs, and eliminates server-side data privacy concerns. All data remains on the user's device.

2. **Direct API Integration**: Making API calls directly from the browser to Google Gemini API simplifies the architecture. API keys are stored in environment variables and bundled during build (acceptable for free-tier API with rate limits).

3. **LocalStorage for Persistence**: Browser localStorage provides sufficient storage for user preferences and content history (up to 5-10MB typically available). No database setup required.

4. **Parallel API Calls**: Making simultaneous API requests for multiple platforms reduces total generation time from sequential ~20-40 seconds to parallel ~10-15 seconds.

5. **React Context for State**: Using React Context API instead of Redux/Zustand keeps the application simple while providing sufficient state management for this use case.

### Technology Stack

- **Frontend Framework**: React 18.2+ with Vite 5.0+
- **UI Library**: Tailwind CSS 3.4+ with shadcn/ui components
- **Routing**: React Router v6.20+
- **HTTP Client**: Axios 1.6+
- **State Management**: React Context API + useState/useReducer
- **Build Tool**: Vite (faster than Create React App)
- **Deployment**: Vercel (automatic deployments, edge network, free SSL)

## Architecture

### High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "Browser"
        UI[React UI Components]
        Context[React Context State]
        Storage[LocalStorage API]
        API[Gemini API Client]
    end
    
    subgraph "External Services"
        Gemini[Google Gemini API]
    end
    
    UI --> Context
    Context --> Storage
    Context --> API
    API --> Gemini
    Gemini --> API
    API --> Context
    Context --> UI
```

### Application Flow

```mermaid
sequenceDiagram
    participant User
    participant Dashboard
    participant Context
    participant APIClient
    participant Gemini
    participant LocalStorage

    User->>Dashboard: Enter idea, select tone & platforms
    User->>Dashboard: Click "Generate Content"
    Dashboard->>Context: Dispatch generation request
    Context->>APIClient: Generate for each platform
    
    par Parallel API Calls
        APIClient->>Gemini: Generate Instagram content
        APIClient->>Gemini: Generate LinkedIn content
        APIClient->>Gemini: Generate YouTube content
        APIClient->>Gemini: Generate Twitter content
    end
    
    Gemini-->>APIClient: Return generated content
    APIClient-->>Context: Update state with results
    Context->>LocalStorage: Save to history
    Context-->>Dashboard: Render results
    Dashboard-->>User: Display tabbed content
```

## Components and Interfaces

### Component Hierarchy

```
App
├── Router
│   ├── LandingPage (first-time users)
│   │   └── OnboardingForm
│   ├── Dashboard (main page)
│   │   ├── IdeaInput
│   │   ├── ToneSelector
│   │   ├── PlatformSelector
│   │   ├── GenerateButton
│   │   └── ResultsDisplay
│   │       ├── PlatformTabs
│   │       └── ContentCard
│   │           ├── EditableContent
│   │           ├── CopyButton
│   │           └── RegenerateButton
│   ├── ContentHistory
│   │   ├── HistoryGrid
│   │   └── HistoryCard
│   │       └── HistoryDetailModal
│   └── Settings
│       ├── PreferencesForm
│       ├── ClearHistoryButton
│       └── ExportDataButton
├── Navigation
└── Footer
```

### Core Component Interfaces

#### IdeaInput Component
```typescript
interface IdeaInputProps {
  value: string;
  onChange: (value: string) => void;
  maxLength: number;
  suggestions?: string[];
  onSuggestionClick: (suggestion: string) => void;
}

// Responsibilities:
// - Render text input with character counter
// - Display AI-generated suggestions based on user niche
// - Validate input length
// - Debounce onChange to avoid excessive re-renders
```

#### ToneSelector Component
```typescript
type ToneOption = 
  | 'professional' 
  | 'casual' 
  | 'motivational' 
  | 'humorous' 
  | 'educational' 
  | 'gen-z';

interface ToneSelectorProps {
  selected: ToneOption;
  onChange: (tone: ToneOption) => void;
  defaultTone?: ToneOption;
}

// Responsibilities:
// - Render dropdown or button group for tone selection
// - Display tone descriptions on hover
// - Pre-select default tone from user preferences
```

#### PlatformSelector Component
```typescript
type Platform = 'instagram' | 'linkedin' | 'youtube' | 'twitter';

interface PlatformSelectorProps {
  selected: Platform[];
  onChange: (platforms: Platform[]) => void;
  defaultPlatforms?: Platform[];
}

// Responsibilities:
// - Render checkboxes for each platform
// - Display platform icons
// - Pre-select default platforms from user preferences
// - Validate at least one platform is selected
```

#### ResultsDisplay Component
```typescript
interface GeneratedContent {
  instagram?: {
    caption: string;
    reelScript: string;
    hashtags: string[];
  };
  linkedin?: {
    post: string;
  };
  youtube?: {
    description: string;
    title: string;
    timestamps?: string;
  };
  twitter?: {
    thread: string[]; // Array of 5 tweets
  };
}

interface ResultsDisplayProps {
  content: GeneratedContent;
  isLoading: boolean;
  error?: Record<Platform, string | null>;
  onCopy: (platform: Platform) => void;
  onRegenerate: () => void;
  onSave: () => void;
  onEdit: (platform: Platform, field: string, value: string) => void;
}

// Responsibilities:
// - Render tabbed interface for each platform
// - Display loading states during generation
// - Show platform-specific errors
// - Provide inline editing for all content fields
// - Handle copy, regenerate, and save actions
```

### Context and State Management

#### AppContext Interface
```typescript
interface UserPreferences {
  userId: string;
  name: string;
  niche?: string;
  defaultTone: ToneOption;
  defaultPlatforms: Platform[];
  createdAt: string;
}

interface ContentHistoryItem {
  id: string;
  idea: string;
  tone: ToneOption;
  platforms: Platform[];
  generatedContent: GeneratedContent;
  createdAt: string;
}

interface AppState {
  // User data
  preferences: UserPreferences | null;
  isFirstTimeUser: boolean;
  
  // Content generation
  currentIdea: string;
  selectedTone: ToneOption;
  selectedPlatforms: Platform[];
  generatedContent: GeneratedContent | null;
  isGenerating: boolean;
  generationErrors: Record<Platform, string | null>;
  
  // History
  contentHistory: ContentHistoryItem[];
  
  // UI state
  activeTab: Platform | null;
}

interface AppContextValue {
  state: AppState;
  actions: {
    // User actions
    setPreferences: (prefs: Partial<UserPreferences>) => void;
    completeOnboarding: (name: string, niche?: string) => void;
    
    // Content generation actions
    setIdea: (idea: string) => void;
    setTone: (tone: ToneOption) => void;
    setPlatforms: (platforms: Platform[]) => void;
    generateContent: () => Promise<void>;
    regenerateContent: () => Promise<void>;
    editContent: (platform: Platform, field: string, value: string) => void;
    
    // History actions
    saveToHistory: () => void;
    deleteHistoryItem: (id: string) => void;
    clearHistory: () => void;
    exportHistory: () => void;
    
    // UI actions
    setActiveTab: (platform: Platform) => void;
    copyToClipboard: (platform: Platform) => void;
  };
}
```

#### Context Implementation Pattern
```typescript
// Use useReducer for complex state updates
const appReducer = (state: AppState, action: Action): AppState => {
  switch (action.type) {
    case 'SET_IDEA':
      return { ...state, currentIdea: action.payload };
    
    case 'START_GENERATION':
      return { 
        ...state, 
        isGenerating: true, 
        generationErrors: {},
        generatedContent: null 
      };
    
    case 'GENERATION_SUCCESS':
      return {
        ...state,
        isGenerating: false,
        generatedContent: action.payload,
      };
    
    case 'GENERATION_ERROR':
      return {
        ...state,
        generationErrors: {
          ...state.generationErrors,
          [action.payload.platform]: action.payload.error,
        },
      };
    
    // ... other cases
  }
};

// Context provider wraps the entire app
export const AppProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [state, dispatch] = useReducer(appReducer, initialState);
  
  // Load from localStorage on mount
  useEffect(() => {
    const prefs = loadPreferences();
    const history = loadHistory();
    dispatch({ type: 'LOAD_DATA', payload: { prefs, history } });
  }, []);
  
  // Save to localStorage on state changes
  useEffect(() => {
    savePreferences(state.preferences);
    saveHistory(state.contentHistory);
  }, [state.preferences, state.contentHistory]);
  
  const actions = {
    generateContent: async () => {
      dispatch({ type: 'START_GENERATION' });
      
      const results = await Promise.allSettled(
        state.selectedPlatforms.map(platform => 
          generateForPlatform(platform, state.currentIdea, state.selectedTone)
        )
      );
      
      // Handle results and errors
      // ...
    },
    // ... other actions
  };
  
  return (
    <AppContext.Provider value={{ state, actions }}>
      {children}
    </AppContext.Provider>
  );
};
```

## Data Models

### LocalStorage Schema

#### User Preferences (Key: "creatormind_preferences")
```typescript
interface StoredPreferences {
  userId: string;              // UUID v4
  name: string;                // User's name
  niche?: string;              // Optional: "Fitness & Wellness", "Technology", etc.
  defaultTone: ToneOption;     // Default: "casual"
  defaultPlatforms: Platform[]; // Default: ["instagram"]
  createdAt: string;           // ISO 8601 timestamp
}

// Example:
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "name": "John Doe",
  "niche": "Fitness & Wellness",
  "defaultTone": "motivational",
  "defaultPlatforms": ["instagram", "linkedin"],
  "createdAt": "2025-02-15T10:00:00.000Z"
}
```

#### Content History (Key: "creatormind_history")
```typescript
interface StoredHistory {
  items: ContentHistoryItem[];
  maxItems: 50;
}

interface ContentHistoryItem {
  id: string;                  // UUID v4
  idea: string;                // Original content idea
  tone: ToneOption;            // Tone used for generation
  platforms: Platform[];       // Platforms generated for
  generatedContent: {
    instagram?: {
      caption: string;
      reelScript: string;
      hashtags: string[];
    };
    linkedin?: {
      post: string;
    };
    youtube?: {
      description: string;
      title: string;
      timestamps?: string;
    };
    twitter?: {
      thread: string[];
    };
  };
  createdAt: string;           // ISO 8601 timestamp
}

// Example:
{
  "items": [
    {
      "id": "660e8400-e29b-41d4-a716-446655440001",
      "idea": "My morning workout routine",
      "tone": "motivational",
      "platforms": ["instagram", "youtube"],
      "generatedContent": {
        "instagram": {
          "caption": "🌅 Rise and grind! Here's my morning workout routine...",
          "reelScript": "Hook: What if I told you...\nMain: 1. Wake up at 5am...",
          "hashtags": ["#fitness", "#morningroutine", "#workout", ...]
        },
        "youtube": {
          "description": "In this video, I share my complete morning workout...",
          "title": "My 30-Minute Morning Workout Routine | Build Consistency",
          "timestamps": "0:00 - Intro\n2:15 - Warm-up\n..."
        }
      },
      "createdAt": "2025-02-15T10:30:00.000Z"
    }
  ],
  "maxItems": 50
}
```

### LocalStorage Helper Functions

```typescript
// Storage keys
const STORAGE_KEYS = {
  PREFERENCES: 'creatormind_preferences',
  HISTORY: 'creatormind_history',
} as const;

// Check if localStorage is available (fails in private browsing)
const isLocalStorageAvailable = (): boolean => {
  try {
    const test = '__storage_test__';
    localStorage.setItem(test, test);
    localStorage.removeItem(test);
    return true;
  } catch {
    return false;
  }
};

// Preferences operations
const loadPreferences = (): UserPreferences | null => {
  if (!isLocalStorageAvailable()) return null;
  
  const stored = localStorage.getItem(STORAGE_KEYS.PREFERENCES);
  if (!stored) return null;
  
  try {
    return JSON.parse(stored);
  } catch {
    return null;
  }
};

const savePreferences = (prefs: UserPreferences): void => {
  if (!isLocalStorageAvailable()) return;
  localStorage.setItem(STORAGE_KEYS.PREFERENCES, JSON.stringify(prefs));
};

// History operations
const loadHistory = (): ContentHistoryItem[] => {
  if (!isLocalStorageAvailable()) return [];
  
  const stored = localStorage.getItem(STORAGE_KEYS.HISTORY);
  if (!stored) return [];
  
  try {
    const parsed = JSON.parse(stored);
    return parsed.items || [];
  } catch {
    return [];
  }
};

const saveHistory = (items: ContentHistoryItem[]): void => {
  if (!isLocalStorageAvailable()) return;
  
  // Enforce max 50 items (FIFO)
  const limitedItems = items.slice(0, 50);
  
  localStorage.setItem(
    STORAGE_KEYS.HISTORY,
    JSON.stringify({ items: limitedItems, maxItems: 50 })
  );
};

const addToHistory = (item: ContentHistoryItem): void => {
  const history = loadHistory();
  const updated = [item, ...history].slice(0, 50); // Newest first, max 50
  saveHistory(updated);
};

const deleteFromHistory = (id: string): void => {
  const history = loadHistory();
  const updated = history.filter(item => item.id !== id);
  saveHistory(updated);
};

const clearHistory = (): void => {
  if (!isLocalStorageAvailable()) return;
  localStorage.removeItem(STORAGE_KEYS.HISTORY);
};

// Export all data
const exportAllData = (): void => {
  const prefs = loadPreferences();
  const history = loadHistory();
  
  const data = {
    preferences: prefs,
    history: history,
    exportedAt: new Date().toISOString(),
  };
  
  const blob = new Blob([JSON.stringify(data, null, 2)], {
    type: 'application/json',
  });
  
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `creatormind-export-${Date.now()}.json`;
  a.click();
  URL.revokeObjectURL(url);
};
```

## Google Gemini API Integration

### API Client Architecture

```typescript
interface GeminiAPIConfig {
  apiKey: string;
  baseURL: string;
  model: string;
  maxRetries: number;
  retryDelay: number;
}

interface GenerationRequest {
  idea: string;
  tone: ToneOption;
  platform: Platform;
}

interface GenerationResponse {
  platform: Platform;
  content: any; // Platform-specific content structure
  error?: string;
}

class GeminiAPIClient {
  private config: GeminiAPIConfig;
  
  constructor() {
    this.config = {
      apiKey: import.meta.env.VITE_GEMINI_API_KEY,
      baseURL: 'https://generativelanguage.googleapis.com/v1',
      model: 'gemini-1.5-pro',
      maxRetries: 2,
      retryDelay: 1000,
    };
  }
  
  async generateContent(request: GenerationRequest): Promise<GenerationResponse> {
    const prompt = this.buildPrompt(request);
    
    try {
      const response = await this.makeRequest(prompt);
      const parsed = this.parseResponse(response, request.platform);
      
      return {
        platform: request.platform,
        content: parsed,
      };
    } catch (error) {
      return {
        platform: request.platform,
        content: null,
        error: this.handleError(error),
      };
    }
  }
  
  private buildPrompt(request: GenerationRequest): string {
    const { idea, tone, platform } = request;
    
    // Platform-specific prompt templates
    const prompts = {
      instagram: `Generate an engaging Instagram caption for the following idea: "${idea}".

Tone: ${tone}

Requirements:
- Use emojis naturally distributed throughout the text
- Keep it under 2200 characters
- Include a clear call-to-action
- Add exactly 10 relevant hashtags at the end
- Make it scroll-stopping and authentic
- Match the ${tone} tone in vocabulary and style

Also generate a 15-30 second Instagram Reel script with:
- Hook (first 3 seconds)
- Main content (3-4 key points)
- Call-to-action

Format your response as JSON:
{
  "caption": "...",
  "reelScript": "Hook: ...\\nMain: ...\\nCTA: ...",
  "hashtags": ["#tag1", "#tag2", ...]
}`,

      linkedin: `Write a professional LinkedIn post about: "${idea}".

Tone: ${tone}

Requirements:
- Professional yet engaging
- 250-300 words
- Include industry-relevant insights
- End with a thought-provoking question
- No hashtags in the middle of text
- Match the ${tone} tone while maintaining professionalism

Format your response as JSON:
{
  "post": "..."
}`,

      youtube: `Create a YouTube video description for: "${idea}".

Tone: ${tone}

Requirements:
- SEO-optimized with natural keyword placement
- 200-250 words
- Include suggested timestamps (format: "0:00 - Intro")
- Add a call-to-action to subscribe
- Suggest an engaging video title
- Match the ${tone} tone

Format your response as JSON:
{
  "description": "...",
  "title": "...",
  "timestamps": "0:00 - Intro\\n..."
}`,

      twitter: `Generate a Twitter thread about: "${idea}".

Tone: ${tone}

Requirements:
- Create exactly 5 tweets
- Each tweet must be under 280 characters
- First tweet must be a hook that grabs attention
- Last tweet should have a call-to-action
- Use line breaks for readability
- Match the ${tone} tone

Format your response as JSON:
{
  "thread": ["Tweet 1...", "Tweet 2...", "Tweet 3...", "Tweet 4...", "Tweet 5..."]
}`,
    };
    
    return prompts[platform];
  }
  
  private async makeRequest(prompt: string, retryCount = 0): Promise<any> {
    const url = `${this.config.baseURL}/models/${this.config.model}:generateContent`;
    
    try {
      const response = await axios.post(
        url,
        {
          contents: [{
            parts: [{
              text: prompt
            }]
          }],
          generationConfig: {
            temperature: 0.9,  // Higher creativity
            topK: 40,
            topP: 0.95,
            maxOutputTokens: 2048,
          },
          safetySettings: [
            {
              category: 'HARM_CATEGORY_HARASSMENT',
              threshold: 'BLOCK_MEDIUM_AND_ABOVE'
            },
            {
              category: 'HARM_CATEGORY_HATE_SPEECH',
              threshold: 'BLOCK_MEDIUM_AND_ABOVE'
            },
            {
              category: 'HARM_CATEGORY_SEXUALLY_EXPLICIT',
              threshold: 'BLOCK_MEDIUM_AND_ABOVE'
            },
            {
              category: 'HARM_CATEGORY_DANGEROUS_CONTENT',
              threshold: 'BLOCK_MEDIUM_AND_ABOVE'
            }
          ]
        },
        {
          headers: {
            'Content-Type': 'application/json',
          },
          params: {
            key: this.config.apiKey,
          },
          timeout: 30000, // 30 second timeout
        }
      );
      
      return response.data;
    } catch (error) {
      // Retry logic with exponential backoff
      if (retryCount < this.config.maxRetries) {
        const delay = this.config.retryDelay * Math.pow(2, retryCount);
        await new Promise(resolve => setTimeout(resolve, delay));
        return this.makeRequest(prompt, retryCount + 1);
      }
      
      throw error;
    }
  }
  
  private parseResponse(response: any, platform: Platform): any {
    // Extract text from Gemini response
    const text = response.candidates?.[0]?.content?.parts?.[0]?.text;
    
    if (!text) {
      throw new Error('No content in API response');
    }
    
    // Parse JSON from response
    try {
      // Extract JSON from markdown code blocks if present
      const jsonMatch = text.match(/```json\n([\s\S]*?)\n```/) || 
                       text.match(/```\n([\s\S]*?)\n```/) ||
                       [null, text];
      
      const jsonText = jsonMatch[1] || text;
      return JSON.parse(jsonText.trim());
    } catch {
      // Fallback: return raw text if JSON parsing fails
      return { raw: text };
    }
  }
  
  private handleError(error: any): string {
    if (axios.isAxiosError(error)) {
      if (error.response?.status === 429) {
        return 'Rate limit reached. Please try again in a few minutes.';
      }
      if (error.response?.status === 401 || error.response?.status === 403) {
        return 'API configuration error. Please contact support.';
      }
      if (error.code === 'ECONNABORTED' || error.code === 'ETIMEDOUT') {
        return 'Request timeout. Please check your internet connection.';
      }
      if (!error.response) {
        return 'Network error. Please check your internet connection.';
      }
    }
    
    return 'An unexpected error occurred. Please try again.';
  }
}

// Export singleton instance
export const geminiClient = new GeminiAPIClient();
```

### Parallel Generation Strategy

```typescript
// Generate content for multiple platforms in parallel
const generateMultiPlatformContent = async (
  idea: string,
  tone: ToneOption,
  platforms: Platform[]
): Promise<Record<Platform, any>> => {
  // Create array of generation promises
  const promises = platforms.map(platform =>
    geminiClient.generateContent({ idea, tone, platform })
  );
  
  // Execute all requests in parallel
  const results = await Promise.allSettled(promises);
  
  // Process results
  const content: Record<Platform, any> = {};
  const errors: Record<Platform, string> = {};
  
  results.forEach((result, index) => {
    const platform = platforms[index];
    
    if (result.status === 'fulfilled') {
      if (result.value.error) {
        errors[platform] = result.value.error;
      } else {
        content[platform] = result.value.content;
      }
    } else {
      errors[platform] = 'Generation failed. Please try again.';
    }
  });
  
  return { content, errors };
};
```

