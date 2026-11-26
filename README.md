# AI-Powered Customer Assistant Bot | Yapay Zekâ Destekli Müşteri Asistanı
---

# 🇬🇧 English

## About the Project

An AI-powered customer assistant developed to help customers access product information, stock availability, and product-related troubleshooting support.

This project was developed as part of the **Tech İstanbul – Chatbot & Conversational AI Development Bootcamp Final Project** and deployed through Vercel.

The assistant combines AI agent capabilities, structured product data, and a document-based knowledge base to provide contextual and useful answers to customer questions.

## Features

- **AI-powered conversational interface:** Understands customer questions in natural language.
- **Product information:** Provides information about products and their details.
- **Stock availability:** Helps customers check product availability.
- **RAG-based knowledge retrieval:** Uses product manuals and documentation to answer technical questions.
- **AI agent & tool calling:** Selects relevant data sources and tools depending on the user's request.
- **Customer-focused data access:** Designed to provide customer-relevant information without exposing internal customer records.
- **Deployment:** Hosted and deployed through Vercel.

## Architecture

The AI agent connects to structured product data, a document-based knowledge base, and additional tools to generate contextual responses.

```mermaid
flowchart TD
    A[Customer] --> B[Customer Assistant]
    B --> C[AI Agent]
    C --> D[Product Data - Google Sheets]
    C --> E[RAG Knowledge Base]
    C --> F[Additional Tools]
    D --> G[Response Generation]
    E --> G
    F --> G
    G --> H[Customer Response]
```

## Technologies

| Technology | Description |
|---|---|
| AI Agent | Natural language understanding and response generation |
| n8n | Workflow automation and AI agent orchestration |
| Telegram | Chatbot communication interface |
| Google Sheets | Structured product and stock data |
| RAG | Retrieval of information from product documents |
| PostgreSQL / pgvector | Vector-based information retrieval infrastructure |
| HTTP Request Tools | External API integrations |
| Vercel | Application deployment |

<sub>Adjust this list according to the technologies actually used in your final implementation.</sub>

## How It Works

1. The customer sends a question through the chatbot.
2. The AI agent analyzes the question.
3. The agent selects the appropriate data source or tool.
4. Product information or relevant documentation is retrieved.
5. The AI generates a contextual response.
6. The response is delivered to the customer.

## RAG (Retrieval-Augmented Generation)

The assistant uses a document-based retrieval approach to answer product-related technical questions.

The knowledge base can be used to support queries related to:

- Product usage
- Troubleshooting
- Technical documentation
- Maintenance instructions

## Data Access & Privacy

The customer assistant is designed to access only customer-relevant information, such as product details, inventory data and product documentation.

Internal customer records and confidential company information are not intended to be accessible through the customer-facing agent.

## Deployment

The application has been deployed using **Vercel**.

🔗 **Live Demo:** https://n8nwithpetshop.vercel.app/

## Project Goals

This project demonstrates practical experience in:

- Conversational AI
- AI agents
- Workflow automation
- Retrieval-Augmented Generation (RAG)
- Tool calling
- Data integration
- Customer support automation
- Web application deployment

---
## Screenshots | Ekran Görüntüleri

<table>
  <tr>
    <td align="center">
      <b>Screenshot 1</b><br>
      <img src="images/Ekran%20g%C3%B6r%C3%BCnt%C3%BCs%C3%BC%202026-11-26%20190026.png" width="400">
    </td>
    <td align="center">
      <b>Screenshot 2</b><br>
      <img src="images/Ekran%20g%C3%B6r%C3%BCnt%C3%BCs%C3%BC%202026-11-26%20190040.png" width="400">
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Screenshot 3</b><br>
      <img src="images/Ekran%20g%C3%B6r%C3%BCnt%C3%BCs%C3%BC%202026-11-26%20190059.png" width="400">
    </td>
    <td align="center">
      <b>Screenshot 4</b><br>
      <img src="images/Ekran%20g%C3%B6r%C3%BCnt%C3%BCs%C3%BC%202026-11-26%20191026.png" width="400">
    </td>
  </tr>
</table>


# 🇹🇷 Türkçe

## Proje Hakkında

Müşterilerin ürün bilgilerine, stok durumlarına ve ürünlerle ilgili teknik destek bilgilerine kolayca ulaşabilmesini sağlamak amacıyla geliştirilmiş yapay zekâ destekli bir müşteri asistanıdır.

Proje, **Tech İstanbul – Chatbot ve Konuşma AI Geliştirme Bootcamp Bitirme Projesi** kapsamında geliştirilmiş ve Vercel üzerinden yayına alınmıştır.

Yapay zekâ ajanı, yapılandırılmış ürün verilerini ve doküman tabanlı bilgi kaynaklarını kullanarak müşteri sorularına bağlama uygun yanıtlar sunmayı amaçlamaktadır.

## Özellikler

- **Yapay zekâ destekli sohbet:** Kullanıcıların doğal dilde yazdığı soruları anlayabilir.
- **Ürün bilgileri:** Ürünlerle ilgili detayları sunabilir.
- **Stok sorgulama:** Ürünlerin stok durumuyla ilgili bilgi sağlayabilir.
- **RAG destekli bilgi erişimi:** Ürün kılavuzları ve dokümanlardan bilgi alarak teknik soruları yanıtlayabilir.
- **AI Agent ve tool calling:** Kullanıcının sorusuna göre ilgili veri kaynağını veya aracı seçebilir.
- **Müşteriye yönelik bilgi erişimi:** Müşterilerin yalnızca kendileri için gerekli bilgilere erişmesini hedefleyen bir yapı ile tasarlanmıştır.
- **Yayına alma:** Vercel üzerinden deploy edilmiştir.

## Sistem Mimarisi

Yapay zekâ ajanı, yapılandırılmış ürün verileri, doküman tabanlı bilgi havuzu ve ek araçlarla bağlantılı çalışarak kullanıcı sorularına yanıt oluşturur.

```mermaid
flowchart TD
    A[Müşteri] --> B[Müşteri Asistanı]
    B --> C[AI Agent]
    C --> D[Ürün Verileri - Google Sheets]
    C --> E[RAG Bilgi Tabanı]
    C --> F[Ek Araçlar]
    D --> G[Yanıt Oluşturma]
    E --> G
    F --> G
    G --> H[Müşteriye Yanıt]
```

## Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| AI Agent | Doğal dil anlama ve yanıt oluşturma |
| n8n | Workflow otomasyonu ve AI agent akışlarının yönetimi |
| Telegram | Chatbot iletişim arayüzü |
| Google Sheets | Yapılandırılmış ürün ve stok verileri |
| RAG | Ürün dokümanlarından bilgi erişimi |
| PostgreSQL / pgvector | Vektör tabanlı bilgi erişim altyapısı |
| HTTP Request Tools | Harici API entegrasyonları |
| Vercel | Uygulamanın yayına alınması |

<sub>Bu listeyi projende gerçekten kullandığın teknolojilere göre güncelleyebilirsin.</sub>

## Çalışma Mantığı

1. Müşteri chatbot üzerinden sorusunu iletir.
2. AI Agent gelen soruyu analiz eder.
3. Sorunun içeriğine göre uygun veri kaynağını veya aracı seçer.
4. Ürün bilgileri ya da ilgili dokümanlardan veriler alınır.
5. Yapay zekâ elde edilen bilgileri değerlendirerek yanıt oluşturur.
6. Yanıt müşteriye iletilir.

## RAG (Retrieval-Augmented Generation)

Proje kapsamında, ürünlerle ilgili teknik soruların yanıtlanabilmesi için doküman tabanlı bilgi erişim yaklaşımı kullanılmaktadır.

Bilgi tabanı aşağıdaki konularda destek sunmak amacıyla kullanılabilir:

- Ürün kullanım bilgileri
- Teknik sorunların çözümü
- Ürün kılavuzları
- Bakım ve kullanım talimatları

## Veri Erişimi ve Güvenlik

Müşteri asistanı, müşterilere gerekli olan ürün bilgileri, stok verileri ve ürün dokümanlarına erişecek şekilde tasarlanmıştır.

Müşteri botunun diğer müşterilere ait özel kayıtlar, cari bilgiler veya şirket içi gizli verilere erişmemesi hedeflenmiştir.

## Yayına Alma

Uygulama **Vercel** üzerinden deploy edilerek çevrimiçi erişime açılmıştır.

🔗 **Canlı Demo:** https://n8nwithpetshop.vercel.app/

## Proje ile Kazanılan Deneyimler

Bu proje kapsamında aşağıdaki konularda uygulamalı deneyim kazanılması hedeflenmiştir:

- Conversational AI
- AI Agent geliştirme
- Workflow otomasyonu
- RAG (Retrieval-Augmented Generation)
- Tool Calling
- Veri entegrasyonu
- Müşteri destek otomasyonu
- Web uygulaması deploy süreçleri

---

**Tech İstanbul – Chatbot ve Konuşma AI Geliştirme Bootcamp Bitirme Projesi**
