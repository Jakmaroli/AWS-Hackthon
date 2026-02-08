# Jan-Sahayak (The Citizen’s Helper) – Design Document

## 1. Overview
Jan-Sahayak is a mobile-friendly web application designed to help Indian citizens
understand government notices and official documents written in complex English.
The system uses AI to extract text from document images and explain the content
in simple local languages such as Hindi and Marathi, along with clear next steps.

---

## 2. System Architecture
The system follows a simple cloud-based architecture using AWS AI services.

User → Web Application → Backend → AI Services → Explained Output

---

## 3. Components

### 3.1 Frontend
- Built using **Streamlit**
- Mobile-friendly interface
- Allows users to upload document images
- Displays explanation, summary, and next steps

### 3.2 Backend
- Implemented using **Python**
- Uses **AWS Boto3** to interact with AWS services
- Handles document processing and AI responses

### 3.3 AI & Cloud Services
- **AWS Textract**: Extracts text from uploaded document images
- **Amazon Bedrock**: Generates simplified explanations and translations
  in local Indian languages

---

## 4. Data Flow
1. User uploads a government document image
2. Image is sent to the backend
3. AWS Textract extracts text from the image
4. Extracted text is sent to Amazon Bedrock
5. Bedrock generates:
   - Simple explanation
   - Local language output
   - Actionable next steps
6. The result is displayed to the user

---

## 5. Technology Stack
- **Frontend:** Streamlit
- **Backend:** Python
- **Cloud Platform:** Amazon Web Services (AWS)
- **OCR Service:** AWS Textract
- **AI Service:** Amazon Bedrock
- **SDK:** AWS Boto3

---

## 6. Security Considerations
- Documents are processed temporarily and not stored permanently
- Secure AWS APIs are used
- No sensitive data is retained after processing

---

## 7. Scalability
- Cloud-based architecture allows easy scaling
- Pay-as-you-use AWS services
- Can support multiple users and documents simultaneously

---

## 8. Future Enhancements
- Support for more Indian languages
- Voice-based explanations for illiterate users
- WhatsApp or SMS-based access
- Offline assistance through government kiosks

---

## 9. Conclusion
Jan-Sahayak provides a simple, scalable, and impactful solution to bridge the
communication gap between government services and citizens by using AI to make
documents easy to understand for everyone.
