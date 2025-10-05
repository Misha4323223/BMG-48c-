# Team Chat Application with AI Integration

## Overview
This is a real-time team chat application built with React and Express, designed for modern team communication. Its primary purpose is to facilitate seamless internal communication and integrate advanced AI capabilities for enhanced productivity and creativity. Key capabilities include real-time messaging, comprehensive file sharing, and AI-powered image generation and editing directly through chat commands. The application aims to provide a unified platform where team members can collaborate efficiently and leverage AI for assistance and automation in a user-friendly interface.

## User Preferences
Preferred communication style: Simple, everyday language (Russian).

## Recent Changes

### October 5, 2025 - Mobile Adaptation Implementation
- **IMPLEMENTED**: Responsive mobile design for wholesale department features (<768px breakpoint)
- **FEATURES**:
  - **Wholesale Tabs Navigation**: Horizontal scrolling layout with icon-only display on mobile, preserving 4-column grid on desktop
  - **Client Detail Modal**: Fullscreen modal (w-full h-full) on mobile with sticky action buttons footer, max-w-2xl on desktop
  - **Create Client Form Wizard**: 3-step wizard form on mobile (Basic Info → Contact & Status → Additional), single form on desktop
- **TECHNICAL**:
  - Conditional rendering based on `useIsMobile` hook (768px breakpoint)
  - Added `scrollbar-hide` CSS utility class for cleaner horizontal scrolling
  - Wizard state management with automatic reset on dialog close
  - Step-level validation preventing advancement without required fields
  - Preserved all desktop functionality without regressions
- **UX IMPROVEMENTS**:
  - Step indicator in wizard title (e.g., "Добавить клиента (2/3)")
  - Disabled "Далее" button when required fields are empty
  - Chevron navigation icons for intuitive wizard flow
  - Mobile-optimized spacing and touch targets
- **STATUS**: ✅ Fully implemented and architect-reviewed

### October 3, 2025 - Universal VK Attachments Processing
- **IMPLEMENTED**: Unified attachment processing system for all VK message synchronization endpoints
- **CHANGES**:
  - Created universal `processVkAttachments()` function to extract URLs from VK API attachment objects
  - Implemented support for 4 attachment types: photos (largest size), documents, videos, audio files
  - Updated all 4 synchronization endpoints to use the same attachment processing logic:
    - `syncSingleVKMessage` (Long Poll real-time messages)
    - `/api/vk/contacts/:vkUserId` (new contact creation with message history)
    - `/api/vk/contacts/:vkUserId/sync-messages` (manual sync for specific contact)
    - `/api/vk/sync` (main VK synchronization)
  - Removed duplicate code - consolidated from 4 different implementations to 1 shared function
- **TECHNICAL**:
  - Function properly handles VK API photo sizes, selecting largest available resolution
  - Safely extracts document metadata (title, size, extension, URL)
  - Processes video attachments with preview images and player URLs
  - Handles audio files with artist and title information
  - All attachments stored as JSON strings in database for consistent parsing on frontend
- **USER BENEFIT**: VK message attachments (photos, documents, videos, audio) now display correctly in all contexts - new messages, synced history, and real-time updates
- **STATUS**: ✅ Fully implemented and tested across all sync endpoints

### October 1, 2025 - Web Search Integration with Clickable Shops (Enhanced v2)
- **IMPLEMENTED**: Extended VK shop analysis feature to support web search results with clickable VK links
- **FEATURES**:
  - Web search results formatted with same clickable shop functionality as VK API analysis
  - **ENHANCED v2**: Added mandatory uniqueness check - each VK link must be unique per shop
  - **ENHANCED v2**: Added validation check - VK group must match shop (not musicians/bloggers)
  - **ENHANCED v2**: AI must SHOW search process explicitly: "🔍 Google Search: '[shop] вконтакте' → result"
  - **ENHANCED**: Step-by-step algorithm enforces: 1) Find shops 2) Search VK for EACH shop 3) Output only with VK links
  - Unified format: bullet points + shop name + VK link on same line (e.g., `• **Shop** — https://vk.com/link`)
  - Enhanced `isWebSearchRequest` detection for shop-finding queries ("найди магазины", "find shops")
- **TECHNICAL**:
  - **ENHANCED v2**: Extended SELF-CHECK with 5 validation points including uniqueness and relevance checks
  - **ENHANCED v2**: Added requirement to display search process in response for transparency
  - **ENHANCED v2**: Provided detailed example showing proper search workflow with step-by-step results
  - **ENHANCED**: Added critical 3-stage algorithm in wholesale AI prompt (ETAP 1-3) with explicit examples
  - **ENHANCED**: Reinforced instructions at prompt start with strict validation rules
  - **ENHANCED**: Updated examples to show multiple Google Search calls (one per shop for VK group finding)
  - Reuses existing `ClickableShops` component with support for markdown bold, separators (—, -, /), and same-line VK links
  - Integration with VK resolving system (`/api/vk/resolve`) and modal window (`VkContactModal`)
  - Browser console confirms successful parsing: "🔗 Found VK link on same line as shop"
- **USER WORKFLOW**: Manager requests "найди магазины женской одежды" → AI uses Google Search → finds shops → searches VK group for EACH shop → validates uniqueness and relevance → formats ONLY shops with unique valid VK links as clickable buttons → manager clicks to open VK contact modal
- **STATUS**: ✅ Enhanced v3:
  - Prompt-level: uniqueness checks, relevance validation, search process transparency, final validation of link format
  - Client-level: deduplication filter to prevent duplicate VK links in UI (ClickableShops component)

### October 1, 2025 - AI Hologram Independent Positioning
- **IMPLEMENTED**: Context-aware hologram positioning system with independent storage for login and chat pages
- **CHANGES**:
  - Restructured chat.tsx layout: moved hologram from fixed overlay to dedicated container within Chat Content Area, positioned to the right of MessageList
  - Added `storageKey` prop to DraggableHologram component for independent localStorage persistence ("hologram-login" vs "hologram-chat")
  - Implemented context-aware positioning: absolute positioning in chats (relative to container) vs fixed in login (centered in form)
  - Added `positionMode` prop with relative parent container in chat.tsx for proper absolute positioning context
- **TECHNICAL**:
  - Modified chat.tsx: Added 350px-wide flex container with `relative` positioning class
  - Updated DraggableHologram: Added storageKey parameter, modified load/save callbacks to use dynamic keys
  - Both contexts use `hideControls={true}` to hide drag/resize UI elements
- **USER BENEFIT**: Hologram size and position settings now persist independently between login page and chat pages, allowing different configurations for each context
- **STATUS**: ✅ Fully implemented and architect-reviewed

### September 20, 2025 - AI Suggestions Feature Implementation
- **IMPLEMENTED**: Complete AI suggestions system for wholesale department VK communication
- **FEATURES**: 
  - Smart context analysis using Gemini AI with conversation history and client profile data
  - Three distinct communication styles: Business (💼), Friendly (😊), Sales (🎯)  
  - One-click suggestion selection that auto-fills message input field
  - Integration with VK contact modal for seamless workflow
- **TECHNICAL**: 
  - React Query integration with `useAiSuggestions` hook for API communication
  - `AiSuggestionsPanel` component with loading states and error handling
  - Backend API endpoint `/api/vk/ai-suggestions` with proper TypeScript types
  - Conversation analysis including message history, lead status, and business potential
- **USER WORKFLOW**: Manager opens VK contact → clicks "ИИ-предложения" → selects appropriate tone → sends message
- **STATUS**: ✅ Fully functional and tested - confirmed working via logs and user feedback

### September 20, 2025 - VK Sync Race Condition Fix
- **RESOLVED**: Critical race condition in VK API synchronization that caused duplicate contact creation
- **IMPLEMENTED**: Atomic locking mechanism (`vkSyncLocks` Map) to prevent concurrent VK sync processes for the same user
- **CREATED**: `syncVkDataWithLock` wrapper function with proper cleanup in `finally` blocks
- **FIXED**: Critical TypeScript errors in VK synchronization including:
  - Proper type casting for `leadStatus` and `businessPotential` fields
  - Safe `Math.round()` usage with null checking for `estimatedOrderValue`
  - Eliminated implicit `any` types in filter and sort functions
- **IMPROVED**: Error handling with proper lock cleanup on all exit paths
- **TESTED**: Confirmed working mechanism via logs showing proper lock acquisition and release

## System Architecture

### Frontend
- **Framework**: React with TypeScript for robust, type-safe development.
- **Build Tool**: Vite for fast development and optimized production builds.
- **Routing**: Wouter for lightweight client-side navigation.
- **State Management**: TanStack Query for server state management, augmented by local React state for UI interactions and WebSocket state for real-time updates.
- **UI Components**: shadcn/ui (built on Radix UI) for accessible, pre-built components, styled with Tailwind CSS for utility-first responsive design.
- **UI/UX Design**: Component-based architecture with reusable chat components (Sidebar, MessageList, MessageInput). Features include drag-and-drop file upload, inline media display, and a responsive, mobile-first layout with a cyberpunk theme using CSS custom properties. Message containers use expanded width constraints (max-w-md sm:max-w-lg lg:max-w-4xl) for improved readability and content display. Image generation and editing are seamlessly integrated via smart command recognition for natural language commands.

### Backend
- **Server**: Express.js providing a RESTful API with modular routes for users and messages, and middleware for logging and error handling.
- **Real-time Communication**: WebSocket support for live messaging, including automatic reconnection and user presence tracking.
- **Database**: PostgreSQL for production storage, with Drizzle ORM for type-safe database interactions. It includes a robust schema for users and messages with file attachment support, automatic storage selection (PostgreSQL or in-memory fallback), and Drizzle migrations for schema versioning.
- **File Handling**: Multer middleware for Express for robust file upload handling.

### AI Integration
- **Smart Image Generation**: An intelligent system ("Art Workshop") allows the AI to decide when to generate images based on conversation context, automatically creating visuals (e.g., "эскиз", "изображение") after the AI "promises" them in the chat. This provides natural language control over image creation without explicit commands.
- **Sales Assistant Functionality**:
    - **Client Management**: Tools for adding, editing, and deleting client records with statuses and categorization.
    - **VK Integration**: Importing contacts and messages from VK, analyzing profiles, and automatically creating leads.
    - **AI-Powered Communication Suggestions**: Context-aware message suggestions for wholesale managers with multiple communication styles (business, friendly, sales) based on conversation analysis and client profile assessment.
    - **VK Community Analysis**: Comprehensive analysis of user subscriptions, competitor identification, market gap analysis, and price comparison within VK communities.
    - **Commercial Proposal Generation**: AI-analyzed, personalized proposals with cost calculation and marketing materials.
    - **AI Sales Assistant**: Provides sales consultations, market analysis, negotiation strategies, and automates reporting.
    - **Web Research**: Automated data collection on companies, competitor analysis, market monitoring, and data verification.
    - **Analytics & Reporting**: Knowledge base, interaction history, and performance tracking.

## External Dependencies

### Core Technologies
- **Neon Database**: Serverless PostgreSQL database solution.
- **Qwen3-235B-A22B**: Flagship MoE AI model used for AI assistant features.
- **Google Gemini 2.0 Flash**: Advanced multimodal AI model for intelligent, context-aware image generation.

### UI Libraries
- **Radix UI**: Unstyled components for accessibility.
- **Lucide React**: Icon library.
- **Embla Carousel**: Touch-friendly carousel component.

### Development & Runtime
- **ESBuild**: Fast JavaScript bundler.
- **TypeScript**: For static type checking.
- **PostCSS**: CSS processing.
- **React Hook Form**: Form validation.
- **Date-fns**: Date utility library.
- **Zod**: Runtime type validation.
- **Class Variance Authority**: For creating component variants.
- **WebSocket (ws)**: Server-side WebSocket implementation.
- **Connect-pg-simple**: PostgreSQL session store for Express.