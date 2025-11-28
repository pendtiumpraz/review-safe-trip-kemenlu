# SARI Chatbot - Technical Review Questions
## Comprehensive Due Diligence Checklist untuk Kemenlu RI

**Document Purpose:** Daftar pertanyaan detail untuk review teknis chatbot SARI  
**Target Audience:** Tim Teknis Kemenlu, Vendor/Developer SARI  
**Version:** 1.0  
**Date:** 27 November 2025

---

## 📋 TABLE OF CONTENTS

1. [AI Model & Technology](#1-ai-model--technology)
2. [Architecture & Infrastructure](#2-architecture--infrastructure)
3. [Backend & API](#3-backend--api)
4. [Frontend & Integration](#4-frontend--integration)
5. [Natural Language Processing](#5-natural-language-processing)
6. [Multi-language Support](#6-multi-language-support)
7. [Prompt Engineering](#7-prompt-engineering)
8. [Data & Training](#8-data--training)
9. [Security & Privacy](#9-security--privacy)
10. [Performance & Scalability](#10-performance--scalability)
11. [Monitoring & Analytics](#11-monitoring--analytics)
12. [Cost & Resource](#12-cost--resource)
13. [Maintenance & Support](#13-maintenance--support)
14. [Compliance & Legal](#14-compliance--legal)
15. [User Experience](#15-user-experience)
16. [3D Avatar Integration](#16-3d-avatar-integration-jika-applicable)
17. [Future Roadmap](#17-future-roadmap)

---

## 1. AI MODEL & TECHNOLOGY

### 1.1 Model Dasar
- [ ] **Model AI apa yang digunakan?**
  - GPT-3.5 / GPT-4 / GPT-4 Turbo?
  - Claude / Claude 2 / Claude 3?
  - Gemini / Gemini Pro / Gemini Ultra?
  - LLaMA / LLaMA 2 / LLaMA 3?
  - Model lain? Sebutkan versi spesifik
  
- [ ] **Kapan terakhir model di-update?**
  - Versi model saat ini?
  - Rencana upgrade ke model terbaru?

- [ ] **Apakah menggunakan custom fine-tuned model?**
  - Jika ya, di-train dengan data apa?
  - Berapa banyak data training?
  - Siapa yang melakukan training?

### 1.2 Online vs Offline

- [ ] **SARI berjalan online atau offline?**
  - 100% online (cloud-based)?
  - Hybrid (sebagian offline)?
  - Fully offline capable?

- [ ] **Jika online, apa dependensi internet?**
  - Minimum bandwidth requirement?
  - Fallback mechanism jika offline?
  - Apakah ada offline mode untuk fitur basic?

- [ ] **Jika offline, bagaimana model di-deploy?**
  - Model size berapa GB?
  - Hardware requirement untuk run offline?
  - Update model offline bagaimana?

### 1.3 API & Vendor

- [ ] **Apakah menggunakan API pihak ketiga?**
  - OpenAI API?
  - Google Cloud AI / Vertex AI?
  - Azure OpenAI Service?
  - Anthropic Claude API?
  - Groq?
  - Hyperbolic?
  - OpenRouter?
  - Self-hosted?

- [ ] **Jika pakai API, apa detail kontrak?**
  - Biaya per 1K tokens (input/output)?
  - Rate limits (requests per minute)?
  - Kontrak jangka panjang atau pay-as-you-go?
  - SLA yang dijamin vendor?
  - Apakah ada lock-in period?

- [ ] **Apakah data dikirim ke third-party?**
  - Data user dikirim ke OpenAI/Google/etc?
  - Apakah vendor menyimpan data?
  - Apakah vendor bisa training dengan data kita?
  - Data retention policy vendor?

### 1.4 Model Alternatives & Backup

- [ ] **Apakah ada backup model?**
  - Jika primary API down, ada fallback?
  - Multi-model strategy?
  - Switching mechanism?

- [ ] **Vendor lock-in mitigation?**
  - Seberapa mudah ganti model/vendor?
  - Apakah prompt/system compatible antar model?

---

## 2. ARCHITECTURE & INFRASTRUCTURE

### 2.1 Server & Hosting

- [ ] **SARI di-run di server mana?**
  - AWS / Google Cloud / Azure / Alibaba Cloud?
  - On-premise server Kemenlu?
  - Hybrid cloud?
  - Region mana? (Singapore, Jakarta, US, EU?)

- [ ] **Apakah menggunakan container?**
  - Docker?
  - Kubernetes?
  - Serverless (Lambda, Cloud Functions)?

- [ ] **Infrastructure as Code?**
  - Terraform?
  - CloudFormation?
  - Ansible?
  - Version controlled?

### 2.2 Database

- [ ] **Database apa yang digunakan?**
  - PostgreSQL / MySQL / MongoDB / Redis?
  - Managed service (RDS, Cloud SQL) atau self-hosted?
  - Database size saat ini?
  - Backup schedule?

- [ ] **Apa yang disimpan di database?**
  - Conversation history?
  - User profiles?
  - Session data?
  - Analytics data?
  - Retention period berapa lama?

- [ ] **Database scaling strategy?**
  - Read replicas?
  - Sharding?
  - Auto-scaling?
  - Disaster recovery plan?

### 2.3 Caching & Performance

- [ ] **Apakah ada caching layer?**
  - Redis / Memcached?
  - CDN untuk static assets?
  - Edge caching?

- [ ] **Response time target?**
  - Average response time saat ini?
  - P95 / P99 latency?
  - Target SLA?

### 2.4 Load Balancing

- [ ] **Load balancer digunakan?**
  - AWS ELB / Google Cloud Load Balancer?
  - Nginx / HAProxy?
  - Auto-scaling rules?

- [ ] **Capacity saat ini?**
  - Berapa concurrent users bisa di-handle?
  - Stress testing sudah dilakukan?
  - Peak traffic berapa?

---

## 3. BACKEND & API

### 3.1 Technology Stack

- [ ] **Backend framework apa yang digunakan?**
  - Node.js (Express, NestJS, Fastify)?
  - Python (Django, Flask, FastAPI)?
  - Java (Spring Boot)?
  - Go (Gin, Echo)?
  - Lainnya?

- [ ] **Programming language version?**
  - Node.js v18, v20?
  - Python 3.10, 3.11, 3.12?
  - Java 11, 17, 21?

- [ ] **Dependency management?**
  - Package manager apa?
  - Dependency versions locked?
  - Security scanning untuk dependencies?

### 3.2 API Design

- [ ] **API architecture?**
  - RESTful API?
  - GraphQL?
  - WebSocket untuk real-time?
  - gRPC?

- [ ] **API endpoints yang tersedia?**
  - `/chat` - untuk send message?
  - `/history` - untuk get conversation?
  - `/feedback` - untuk rating?
  - Authentication endpoints?
  - Admin endpoints?

- [ ] **API documentation?**
  - OpenAPI / Swagger?
  - Postman collection?
  - Up-to-date?

- [ ] **API versioning strategy?**
  - `/v1/`, `/v2/` in URL?
  - Header-based versioning?
  - Backward compatibility?

### 3.3 Authentication & Authorization

- [ ] **Authentication mechanism?**
  - JWT tokens?
  - OAuth 2.0?
  - API keys?
  - Session-based?

- [ ] **Authorization system?**
  - Role-Based Access Control (RBAC)?
  - Attribute-Based Access Control (ABAC)?
  - Roles apa saja yang ada?
    - User?
    - Admin?
    - Moderator?
    - Embassy Staff?
    - Super Admin?

- [ ] **Token management?**
  - Token expiry duration?
  - Refresh token strategy?
  - Token revocation mechanism?

### 3.4 Rate Limiting

- [ ] **Rate limiting implemented?**
  - Per user / per IP / per API key?
  - Limit berapa requests per minute?
  - Throttling strategy?

- [ ] **Protection dari abuse?**
  - DDoS protection?
  - Bot detection?
  - CAPTCHA untuk suspicious activity?

---

## 4. FRONTEND & INTEGRATION

### 4.1 Integration Method

- [ ] **Bagaimana SARI terintegrasi dengan Safe Travel app?**
  - Native module?
  - WebView?
  - iframe?
  - SDK?

- [ ] **Communication method?**
  - HTTP/HTTPS API calls?
  - WebSocket untuk real-time?
  - Server-Sent Events (SSE)?

- [ ] **Offline capability di frontend?**
  - Local caching?
  - Service workers?
  - Queue messages saat offline?

### 4.2 UI Components

- [ ] **Chat UI framework?**
  - Custom built?
  - Pre-built library (React Chat UI, etc)?
  - Open source atau proprietary?

- [ ] **Rich media support?**
  - Images?
  - Videos?
  - Documents (PDF)?
  - Quick reply buttons?
  - Carousel cards?

- [ ] **Accessibility features?**
  - Screen reader support?
  - Keyboard navigation?
  - High contrast mode?
  - Font size adjustment?

---

## 5. NATURAL LANGUAGE PROCESSING

### 5.1 NLP Pipeline

- [ ] **NLP processing pipeline?**
  - Input sanitization?
  - Tokenization method?
  - Entity recognition (NER)?
  - Intent classification?
  - Sentiment analysis?

- [ ] **Pre-processing steps?**
  - Text normalization?
  - Spelling correction?
  - Slang/informal language handling?

- [ ] **Post-processing steps?**
  - Response filtering?
  - Content moderation?
  - PII (Personal Identifiable Information) detection?

### 5.2 Context Management

- [ ] **Conversation context handling?**
  - Berapa message history disimpan?
  - Context window size (tokens)?
  - Session timeout berapa lama?

- [ ] **Long-term memory?**
  - Apakah SARI "ingat" user dari conversation sebelumnya?
  - User preferences disimpan?
  - Knowledge base personal?

### 5.3 Intent Recognition

- [ ] **Intent detection system?**
  - Rule-based?
  - ML model?
  - Hybrid?

- [ ] **Intents apa saja yang di-support?**
  - Emergency assistance?
  - Information query?
  - Document help?
  - Embassy services?
  - Travel registration?
  - Language learning?
  - Community connection?
  - Complaint/feedback?

- [ ] **Fallback mechanism?**
  - Apa yang terjadi jika intent tidak terdeteksi?
  - Escalation ke human agent?
  - Generic response?

---

## 6. MULTI-LANGUAGE SUPPORT

### 6.1 Language Coverage

- [ ] **Bahasa apa saja yang currently supported?**
  - Bahasa Indonesia?
  - English?
  - Arabic?
  - Mandarin?
  - Japanese?
  - Korean?
  - Thai?
  - Vietnamese?
  - Bahasa daerah (Jawa, Sunda, Batak, etc)?
  - Total berapa bahasa?

- [ ] **Language quality per bahasa?**
  - Native speaker tested?
  - Translation quality score?
  - Apakah ada bahasa yang lebih baik dari yang lain?

### 6.2 Translation System

- [ ] **Translation method?**
  - Machine translation (Google Translate, DeepL)?
  - Built-in model multilingual (GPT-4 multilingual)?
  - Human translation?
  - Hybrid?

- [ ] **Translation accuracy?**
  - Accuracy rate per language pair?
  - Quality assurance process?
  - How to handle idioms / slang?

- [ ] **Language detection?**
  - Auto-detect input language?
  - Confidence threshold?
  - Fallback jika detection salah?

### 6.3 Localization

- [ ] **Cultural localization?**
  - Date/time format per locale?
  - Number format?
  - Currency?
  - Cultural appropriateness check?

- [ ] **Content adaptation?**
  - Apakah response di-adapt per budaya?
  - Example: Formal vs informal tone per bahasa?

---

## 7. PROMPT ENGINEERING

### 7.1 System Prompt

- [ ] **System prompt apa yang digunakan?**
  - Boleh lihat full system prompt?
  - Berapa panjang system prompt (tokens)?
  - Sejak kapan last updated?

- [ ] **System prompt structure?**
  ```
  Example struktur:
  - Role definition: "You are SARI, AI assistant for..."
  - Personality: "Empathetic, helpful, professional..."
  - Rules: "Never provide medical/legal advice..."
  - Knowledge cutoff: "Current knowledge up to..."
  - Response format: "Always respond in user's language..."
  ```

- [ ] **Personality & tone guidelines?**
  - Formal atau casual?
  - Empathetic keywords?
  - Prohibited words/phrases?
  - Emoji usage?

### 7.2 Prompt Templates

- [ ] **Apakah ada prompt templates untuk scenarios berbeda?**
  - Emergency scenario prompt?
  - Information query prompt?
  - Counseling/empathy prompt?
  - Language learning prompt?

- [ ] **Few-shot examples dalam prompt?**
  - Apakah ada contoh conversation dalam prompt?
  - Berapa examples?

### 7.3 Prompt Optimization

- [ ] **Prompt testing & optimization?**
  - A/B testing prompts?
  - Version control untuk prompts?
  - Metrics untuk evaluate prompt quality?

- [ ] **Token optimization?**
  - Strategi untuk minimize token usage?
  - Cost-benefit analysis prompt length?

### 7.4 Dynamic Prompts

- [ ] **Context injection ke prompt?**
  - User info (name, location, language)?
  - Current time/date?
  - User history summary?
  - Knowledge base retrieval?

- [ ] **Prompt chaining?**
  - Multi-step reasoning?
  - Self-correction mechanisms?

---

## 8. DATA & TRAINING

### 8.1 Training Data

- [ ] **Apakah model di-train dengan custom data?**
  - Data apa yang digunakan?
  - Berapa banyak conversation examples?
  - Data dari mana sumbernya?

- [ ] **Data labeling?**
  - Siapa yang melabel data?
  - Quality control process?
  - Inter-annotator agreement?

- [ ] **Data bias mitigation?**
  - Apakah data di-check untuk bias?
  - Gender/race/religion bias?
  - Geographic representation?

### 8.2 Knowledge Base

- [ ] **Apakah ada knowledge base eksternal?**
  - Dokumen apa saja (embassy info, visa requirements, etc)?
  - Berapa banyak documents?
  - Format: structured (JSON, SQL) atau unstructured (PDF, docs)?

- [ ] **Knowledge retrieval system?**
  - RAG (Retrieval-Augmented Generation)?
  - Vector database (Pinecone, Weaviate, Chroma)?
  - Semantic search?
  - Keyword search?

- [ ] **Knowledge update frequency?**
  - Manual update?
  - Auto-sync dari sources?
  - Version control untuk knowledge?

### 8.3 Continuous Learning

- [ ] **Apakah SARI "belajar" dari user interactions?**
  - Fine-tuning periodik?
  - User feedback incorporated?
  - How often re-training?

- [ ] **Feedback loop?**
  - User ratings → model improvement?
  - Human review → training data?
  - A/B testing → prompt optimization?

---

## 9. SECURITY & PRIVACY

### 9.1 Data Security

- [ ] **Encryption?**
  - Data at rest: encrypted? Algorithm apa (AES-256)?
  - Data in transit: TLS version? (TLS 1.3?)
  - Database encryption?
  - Key management: AWS KMS, Azure Key Vault?

- [ ] **Access control?**
  - Who can access production data?
  - Audit logs untuk data access?
  - Principle of least privilege enforced?

- [ ] **Secrets management?**
  - API keys disimpan dimana?
  - HashiCorp Vault / AWS Secrets Manager?
  - Rotation policy?

### 9.2 Privacy

- [ ] **Data retention policy?**
  - Conversation history disimpan berapa lama?
  - User data deletion process?
  - GDPR "Right to be forgotten" compliance?

- [ ] **PII (Personal Identifiable Information) handling?**
  - Apakah PII di-detect dan di-mask?
  - Logging: apakah PII ter-log?
  - Anonymization process?

- [ ] **Data sharing?**
  - Apakah data dibagikan ke third-party?
  - Data aggregation untuk analytics?
  - Opt-in/opt-out mechanism?

### 9.3 Security Testing

- [ ] **Penetration testing?**
  - Kapan terakhir pen-test?
  - Siapa yang melakukan (internal/external)?
  - Findings dan remediation?

- [ ] **Vulnerability scanning?**
  - Automated scanning tools?
  - Frequency (daily, weekly)?
  - Critical vulnerabilities SLA?

- [ ] **Security certifications?**
  - ISO 27001?
  - SOC 2 Type II?
  - Others?

### 9.4 Content Safety

- [ ] **Content moderation?**
  - Inappropriate content detection?
  - Profanity filter?
  - Hate speech detection?

- [ ] **Safety guidelines untuk SARI responses?**
  - Prohibited topics (medical advice, legal advice)?
  - Harmful content prevention?
  - Misinformation checking?

- [ ] **User safety features?**
  - Block/report functionality?
  - Human escalation untuk dangerous situations?
  - Emergency contact automatic trigger?

---

## 10. PERFORMANCE & SCALABILITY

### 10.1 Current Performance

- [ ] **Response time metrics?**
  - Average response time? (target: <2s?)
  - P50, P95, P99 latency?
  - Cold start time?

- [ ] **Throughput?**
  - Requests per second (RPS) saat ini?
  - Maximum tested RPS?

- [ ] **Error rates?**
  - 5xx errors percentage?
  - 4xx errors percentage?
  - Timeout rates?

### 10.2 Scalability

- [ ] **Horizontal scaling capability?**
  - Auto-scaling configured?
  - Min/max instances?
  - Scaling triggers (CPU, memory, queue length)?

- [ ] **Load testing results?**
  - Load test scenario?
  - Results: berapa users bisa di-handle?
  - Bottlenecks yang ditemukan?

- [ ] **Database scalability?**
  - Connection pooling?
  - Query optimization?
  - Slow query monitoring?

### 10.3 Availability

- [ ] **Uptime SLA?**
  - Target uptime (99.9%, 99.95%, 99.99%)?
  - Actual uptime last 3/6/12 months?
  - Downtime incidents?

- [ ] **Redundancy?**
  - Multi-AZ deployment?
  - Multi-region?
  - Disaster recovery plan?

- [ ] **Failover strategy?**
  - Automatic failover?
  - Failover time (RPO/RTO)?

---

## 11. MONITORING & ANALYTICS

### 11.1 System Monitoring

- [ ] **Monitoring tools?**
  - Prometheus + Grafana?
  - Datadog / New Relic / AppDynamics?
  - CloudWatch / Stackdriver?

- [ ] **Alerts configured?**
  - High error rate alert?
  - High latency alert?
  - Resource utilization alert?
  - Alert channels (email, Slack, PagerDuty)?

- [ ] **Logging system?**
  - Centralized logging (ELK stack, Splunk)?
  - Log retention period?
  - Log levels (DEBUG, INFO, WARN, ERROR)?

### 11.2 User Analytics

- [ ] **Conversation analytics?**
  - Total conversations per day/week/month?
  - Average messages per conversation?
  - Session duration?

- [ ] **User metrics?**
  - Daily Active Users (DAU)?
  - Monthly Active Users (MAU)?
  - User retention rate?
  - Churn rate?

- [ ] **Intent analytics?**
  - Most common intents?
  - Intent resolution rate?
  - Unrecognized intent rate?

### 11.3 Quality Metrics

- [ ] **Response quality tracking?**
  - User satisfaction rating?
  - Thumbs up/down percentage?
  - CSAT (Customer Satisfaction) score?
  - NPS (Net Promoter Score)?

- [ ] **Conversation completion rate?**
  - Berapa % conversation resolved tanpa escalation?
  - Average turns to resolution?

- [ ] **False positive/negative rates?**
  - Intent classification accuracy?
  - Entity extraction accuracy?

---

## 12. COST & RESOURCE

### 12.1 Infrastructure Cost

- [ ] **Monthly infrastructure cost?**
  - Server/compute cost?
  - Database cost?
  - Storage cost?
  - Network/bandwidth cost?
  - Total per bulan?

- [ ] **Cost per user?**
  - Cost per active user per bulan?
  - Cost per conversation?
  - Trend: increasing or decreasing?

### 12.2 AI Model Cost

- [ ] **API call costs?**
  - Cost per 1K tokens (input/output)?
  - Average tokens per conversation?
  - Total API cost per bulan?

- [ ] **Cost optimization strategy?**
  - Prompt compression?
  - Response caching?
  - Model downgrade untuk simple queries?

### 12.3 Human Resources

- [ ] **Team size?**
  - Developers: berapa orang?
  - DevOps: berapa orang?
  - QA: berapa orang?
  - Content creators (prompt engineers)?

- [ ] **Support team?**
  - 24/7 support?
  - Response time SLA?

---

## 13. MAINTENANCE & SUPPORT

### 13.1 Development Workflow

- [ ] **Source code management?**
  - Git repository (GitHub, GitLab, Bitbucket)?
  - Branching strategy (Gitflow, trunk-based)?
  - Code review process?

- [ ] **CI/CD pipeline?**
  - CI tool (Jenkins, GitHub Actions, GitLab CI)?
  - Automated testing?
  - Deployment frequency?
  - Rollback procedure?

- [ ] **Testing strategy?**
  - Unit tests coverage (target: 80%?)?
  - Integration tests?
  - End-to-end tests?
  - Performance tests?

### 13.2 Updates & Upgrades

- [ ] **Update frequency?**
  - Feature releases: berapa kali per bulan?
  - Bug fixes: berapa lama SLA?
  - Security patches: SLA?

- [ ] **Changelog maintained?**
  - User-facing changelog?
  - Technical changelog?
  - Release notes?

### 13.3 Support

- [ ] **Support channels?**
  - Email?
  - Ticketing system?
  - Phone support?
  - Emergency hotline?

- [ ] **SLA untuk support?**
  - Response time untuk critical issues?
  - Resolution time target?

---

## 14. COMPLIANCE & LEGAL

### 14.1 Data Compliance

- [ ] **Compliance certifications?**
  - GDPR compliant?
  - Indonesia UU PDP compliant?
  - CCPA (California)?
  - Other regional requirements?

- [ ] **Data residency?**
  - Data disimpan di Indonesia?
  - Jika di luar negeri, negara mana?
  - Cross-border data transfer mechanism?

### 14.2 Legal Documentation

- [ ] **Terms of Service (ToS)?**
  - ToS reviewed by legal team?
  - User consent mechanism?
  - Last updated when?

- [ ] **Privacy Policy?**
  - Clearly stated data collection practices?
  - User rights explained?
  - Contact info untuk privacy concerns?

- [ ] **Data Processing Agreement (DPA)?**
  - DPA dengan vendor AI (OpenAI, etc)?
  - DPA dengan hosting provider?

### 14.3 Audit & Compliance

- [ ] **Regular audits?**
  - Internal audit frequency?
  - External audit (third-party)?
  - Compliance checks?

- [ ] **Incident reporting?**
  - Breach notification procedure?
  - Compliance reporting to authorities?

---

## 15. USER EXPERIENCE

### 15.1 Conversation Quality

- [ ] **Response accuracy?**
  - Measured how?
  - Current accuracy rate?
  - Common errors?

- [ ] **Response relevance?**
  - Off-topic response rate?
  - User feedback on relevance?

- [ ] **Response tone?**
  - User satisfaction with empathy?
  - Tone consistency?

### 15.2 User Feedback

- [ ] **Feedback collection mechanism?**
  - In-conversation rating?
  - Post-conversation survey?
  - Separate feedback form?

- [ ] **Feedback analysis?**
  - Manual review?
  - Sentiment analysis?
  - Categorization?

- [ ] **Feedback action?**
  - How feedback translates to improvements?
  - Feedback loop close rate?

### 15.3 User Education

- [ ] **Onboarding untuk first-time users?**
  - Tutorial?
  - Sample questions?
  - Capability disclosure?

- [ ] **Help documentation?**
  - FAQ?
  - User guide?
  - Video tutorials?

---

## 16. 3D AVATAR INTEGRATION (Jika Applicable)

### 16.1 Avatar Technology

- [ ] **3D avatar technology yang digunakan?**
  - VRM format?
  - Unity / Unreal Engine?
  - Three.js / Babylon.js?
  - Ready Player Me?
  - Custom solution?

- [ ] **Avatar model specs?**
  - Poly count?
  - File size?
  - Texture resolution?
  - Rigging system?

### 16.2 Animation & Interaction

- [ ] **Lip sync technology?**
  - Phoneme-based?
  - Audio-driven?
  - Text-to-speech integrated?
  - Language-specific lip sync?

- [ ] **Emotion expression?**
  - Berapa emotion states?
  - Emotion detection dari conversation?
  - Manual triggers atau automatic?

- [ ] **Gestures & body language?**
  - Hand gestures available?
  - Head movements?
  - Eye tracking?
  - Breathing animation?

### 16.3 Performance

- [ ] **Rendering performance?**
  - FPS target (60fps desktop, 30fps mobile)?
  - Device compatibility?
  - Low-end device support?

- [ ] **Loading time?**
  - Initial load time?
  - Lazy loading strategy?
  - Progressive loading?

- [ ] **Bandwidth requirement?**
  - File size to download?
  - Streaming vs download?

---

## 17. FUTURE ROADMAP

### 17.1 Planned Features

- [ ] **Fitur apa yang planned untuk 6 bulan kedepan?**
  - Voice input/output?
  - Video call support?
  - Image understanding (vision)?
  - Document upload & analysis?
  - Proactive notifications?
  - Integration dengan services lain?

### 17.2 Model Upgrades

- [ ] **Rencana upgrade model AI?**
  - Upgrade ke GPT-5 / Claude 4 / Gemini 2?
  - Timeline?
  - Expected improvements?

- [ ] **Fine-tuning plans?**
  - Custom model training?
  - Data collection strategy?

### 17.3 Scalability Plans

- [ ] **Expansion plans?**
  - Target user growth?
  - Geographic expansion?
  - New language support?

- [ ] **Infrastructure scaling roadmap?**
  - When to upgrade?
  - Budget allocated?

---

## 18. VENDOR & CONTRACT DETAILS

### 18.1 Vendor Information

- [ ] **Siapa vendor/developer SARI?**
  - Nama company?
  - Lokasi (Indonesia atau luar negeri)?
  - Sudah berapa lama beroperasi?
  - Portfolio/track record?

- [ ] **Team composition?**
  - Team size?
  - Expertise areas?
  - Key personnel?

### 18.2 Contract Details

- [ ] **Kontrak duration?**
  - Start date?
  - End date?
  - Renewal terms?

- [ ] **Deliverables dalam kontrak?**
  - Defined features?
  - Performance SLAs?
  - Support commitments?

- [ ] **Payment terms?**
  - Fixed price atau time & materials?
  - Milestone-based payments?
  - Total contract value?

### 18.3 Ownership & IP

- [ ] **Intellectual Property (IP) ownership?**
  - Code ownership: Kemenlu atau vendor?
  - Data ownership?
  - Model weights ownership (if fine-tuned)?

- [ ] **Source code access?**
  - Kemenlu punya akses full source code?
  - Escrow agreement?
  - Documentation completeness?

- [ ] **Exit strategy?**
  - Knowledge transfer plan?
  - Transition period jika ganti vendor?
  - Data export mechanism?

---

## 19. INTEGRATION WITH SAFE TRAVEL ECOSYSTEM

### 19.1 Safe Travel App Integration

- [ ] **Integration level dengan Safe Travel app?**
  - Tightly coupled atau loosely coupled?
  - API dependency?
  - Shared authentication?

- [ ] **Data sharing?**
  - User profile data shared?
  - Travel registration data accessible ke SARI?
  - Emergency contact info available?

### 19.2 Other System Integration

- [ ] **Integration dengan sistem Kemenlu lainnya?**
  - Portal Peduli WNI?
  - Passport system?
  - Embassy management system?
  - Visa tracking system?

- [ ] **Third-party integrations?**
  - Flight booking APIs?
  - Weather APIs?
  - Translation APIs?
  - Maps/location APIs?

---

## 20. TESTING & QUALITY ASSURANCE

### 20.1 Testing Coverage

- [ ] **Automated tests?**
  - Unit test coverage percentage?
  - Integration test coverage?
  - E2E test scenarios?

- [ ] **Manual testing?**
  - QA team size?
  - Test cases documented?
  - Regression testing process?

### 20.2 User Acceptance Testing (UAT)

- [ ] **UAT conducted?**
  - Kapan terakhir UAT?
  - Berapa users involved?
  - Findings dan action items?

- [ ] **Beta testing?**
  - Private beta?
  - Public beta?
  - Feedback incorporation?

### 20.3 Conversation Testing

- [ ] **Conversation flow testing?**
  - Happy path scenarios?
  - Edge cases?
  - Error handling?

- [ ] **Multilingual testing?**
  - Native speakers involved?
  - Translation quality validation?
  - Cultural appropriateness check?

---

## 21. DOCUMENTATION

### 21.1 Technical Documentation

- [ ] **System architecture documentation?**
  - Architecture diagrams?
  - Data flow diagrams?
  - Sequence diagrams?

- [ ] **API documentation?**
  - Complete?
  - Up-to-date?
  - Examples included?

- [ ] **Deployment documentation?**
  - Setup instructions?
  - Configuration guide?
  - Troubleshooting guide?

### 21.2 Operational Documentation

- [ ] **Runbooks?**
  - Incident response runbook?
  - Disaster recovery runbook?
  - Scaling runbook?

- [ ] **SOP (Standard Operating Procedures)?**
  - Deployment SOP?
  - Monitoring SOP?
  - Backup & restore SOP?

### 21.3 User Documentation

- [ ] **User guide?**
  - How to use SARI?
  - Best practices?
  - FAQ?

- [ ] **Admin documentation?**
  - Admin panel user guide?
  - Configuration options?
  - User management?

---

## 22. EMERGENCY & CRISIS MANAGEMENT

### 22.1 Emergency Handling

- [ ] **Emergency scenario detection?**
  - Keywords for emergency?
  - Urgency classification (low, medium, high, critical)?
  - Confidence threshold?

- [ ] **Emergency response workflow?**
  - Automatic escalation?
  - Human-in-the-loop?
  - Response time SLA?

- [ ] **Emergency contact integration?**
  - Direct dial to embassy?
  - SMS alert to emergency contacts?
  - Location sharing automatic?

### 22.2 Crisis Communication

- [ ] **Mass notification capability?**
  - Push notification ke all users di region?
  - In-app alerts?
  - Email/SMS broadcast?

- [ ] **Crisis protocols?**
  - Natural disaster response?
  - Political unrest response?
  - Health pandemic response?

---

## 23. ANALYTICS & REPORTING

### 23.1 Dashboard for Kemenlu

- [ ] **Admin dashboard available?**
  - Real-time metrics?
  - Historical reports?
  - Export functionality?

- [ ] **Custom reports?**
  - Conversation volume by region?
  - Issue categorization?
  - Resolution time?
  - User satisfaction trends?

### 23.2 Business Intelligence

- [ ] **BI tools integration?**
  - Tableau / Power BI / Looker?
  - Data warehouse?
  - Data pipeline?

- [ ] **Predictive analytics?**
  - Forecasting demand?
  - Identifying trends?
  - Risk prediction?

---

## PRIORITIZATION CHECKLIST

Jika waktu review terbatas, prioritas tinggi untuk ditanyakan:

### 🔴 CRITICAL (Must Ask)
- [ ] AI model yang digunakan (online/offline, API/self-hosted)
- [ ] Data privacy & security (data disimpan dimana, dikirim ke third-party?)
- [ ] Cost structure (berapa biaya per bulan, per user?)
- [ ] Performance (response time, uptime SLA)
- [ ] Vendor details (siapa, kontrak, IP ownership)
- [ ] Multi-language support (bahasa apa, kualitas?)
- [ ] Emergency handling capability

### 🟡 HIGH PRIORITY (Important)
- [ ] Backend technology stack
- [ ] Authentication & authorization (roles)
- [ ] Prompt engineering strategy
- [ ] Monitoring & analytics
- [ ] Testing & quality assurance
- [ ] Support & maintenance SLA
- [ ] Compliance (GDPR, UU PDP)

### 🟢 MEDIUM PRIORITY (Good to Know)
- [ ] Architecture details
- [ ] Scalability plans
- [ ] Knowledge base & RAG
- [ ] User feedback mechanism
- [
