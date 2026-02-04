# BorderPass AI - System Design Document

## Document Overview

This document provides comprehensive technical design specifications for BorderPass AI, an AI-powered compliance automation system for cross-border e-commerce. The system leverages machine learning, computer vision, and natural language processing to automate product classification, documentation generation, and compliance verification.

**Version**: 1.0  
**Date**: February 2, 2026  
**Team**: BorderPass AI Engineering Team

---

## 1. SYSTEM ARCHITECTURE

### 1.1 High-Level Architecture Overview

The BorderPass AI system follows a microservices architecture pattern with clear separation of concerns, enabling independent scaling and deployment of different components.

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Web Client    │  Mobile Client  │    Third-party APIs         │
│   (React SPA)   │  (React PWA)    │   (Partner Integrations)    │
└─────────┬───────┴─────────┬───────┴─────────┬───────────────────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                           │
┌─────────────────────────────────────────────────────────────────┐
│                     API GATEWAY LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│  • Authentication & Authorization (JWT)                         │
│  • Rate Limiting & Throttling                                  │
│  • Request Routing & Load Balancing                            │
│  • API Versioning & Documentation                              │
│  • Monitoring & Logging                                        │
└─────────────────────────┬───────────────────────────────────────┘
                         │
┌─────────────────────────────────────────────────────────────────┐
│                   MICROSERVICES LAYER                           │
├─────────────┬─────────────┬─────────────┬─────────────┬─────────┤
│    User     │     ML      │  Document   │ Compliance  │ Routing │
│ Management  │  Service    │  Generator  │   Engine    │ Service │
│  Service    │             │   Service   │   Service   │         │
└─────────────┴─────────────┴─────────────┴─────────────┴─────────┘
                         │
┌─────────────────────────────────────────────────────────────────┐
│                      DATA LAYER                                 │
├─────────────┬─────────────┬─────────────┬─────────────┬─────────┤
│ PostgreSQL  │    Redis    │Elasticsearch│   AWS S3    │ InfluxDB│
│ (Primary)   │  (Cache)    │  (Search)   │ (Storage)   │(Metrics)│
└─────────────┴─────────────┴─────────────┴─────────────┴─────────┘
```

### 1.2 Microservices Breakdown

#### API Gateway Service
**Technology**: Kong/AWS API Gateway  
**Responsibilities**:
- Request authentication and authorization
- Rate limiting and DDoS protection
- Request routing to appropriate microservices
- API versioning and backward compatibility
- Centralized logging and monitoring
- CORS handling and security headers

#### User Management Service
**Technology**: FastAPI + PostgreSQL  
**Responsibilities**:
- User registration and authentication
- Role-based access control (RBAC)
- Profile management and preferences
- Subscription and billing integration
- Multi-tenant data isolation
- Audit logging for user activities

#### ML Classification Service
**Technology**: FastAPI + PyTorch + TensorRT  
**Responsibilities**:
- Multi-modal product classification
- HS code prediction with confidence scoring
- Batch processing for catalog uploads
- Model versioning and A/B testing
- Feature extraction and embedding generation
- Real-time inference optimization
#### Document Generator Service
**Technology**: FastAPI + Jinja2 + WeasyPrint  
**Responsibilities**:
- Template-based document generation
- Multi-format output (PDF, XML, JSON)
- Digital signature integration
- Document versioning and history
- Batch document processing
- Custom template management

#### Compliance Engine Service
**Technology**: FastAPI + PostgreSQL + Rules Engine  
**Responsibilities**:
- Real-time compliance validation
- Regulatory database management
- Risk scoring and assessment
- Automated compliance reporting
- Integration with government APIs
- Change detection and alerting

#### Routing Optimization Service
**Technology**: FastAPI + OR-Tools + NetworkX  
**Responsibilities**:
- Multi-criteria route optimization
- FTA benefit analysis and calculation
- Carrier rate comparison
- Transit time estimation
- Carbon footprint calculation
- Cost-benefit analysis reporting

### 1.3 Data Flow Architecture

#### Primary Data Flow: Product Classification
```
Product Input (Image + Text) → 
Feature Extraction (Vision + NLP) → 
Multi-modal Classification → 
Confidence Scoring → 
Human Review (if confidence < 90%) → 
HS Code Assignment → 
Audit Trail Storage
```

#### Secondary Data Flow: Document Generation
```
Classification Results + User Data → 
Template Selection → 
Data Validation → 
Document Generation → 
Digital Signature → 
Storage + Delivery
```

#### Compliance Validation Flow
```
Product + Destination Country → 
Regulatory Rule Matching → 
Restriction Checking → 
License Requirement Validation → 
Risk Assessment → 
Compliance Report Generation
```
### 1.4 Technology Stack Justification

#### Backend Framework: FastAPI
- **Performance**: Async/await support for high concurrency
- **Documentation**: Automatic OpenAPI/Swagger generation
- **Type Safety**: Pydantic models for request/response validation
- **Ecosystem**: Rich Python ML/AI library ecosystem
- **Scalability**: Easy horizontal scaling with stateless design

#### Database: PostgreSQL
- **ACID Compliance**: Critical for financial and compliance data
- **JSON Support**: Flexible schema for regulatory data
- **Full-text Search**: Built-in search capabilities
- **Extensibility**: PostGIS for geographic data, custom functions
- **Reliability**: Proven track record in enterprise applications

#### ML Framework: PyTorch
- **Research-to-Production**: Seamless transition from research to deployment
- **Dynamic Graphs**: Flexibility for complex model architectures
- **TorchScript**: Production optimization and deployment
- **Community**: Large ecosystem and active development
- **Integration**: Native support for computer vision and NLP

#### Frontend: React
- **Component Reusability**: Modular UI development
- **Performance**: Virtual DOM and efficient rendering
- **Ecosystem**: Rich library ecosystem and tooling
- **Developer Experience**: Excellent debugging and development tools
- **Community**: Large community and extensive documentation

---

## 2. DATABASE DESIGN

### 2.1 PostgreSQL Schema Design

#### Core Tables Structure

```sql
-- Users and Authentication
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    company_name VARCHAR(255),
    phone VARCHAR(20),
    country_code CHAR(2) NOT NULL,
    role user_role NOT NULL DEFAULT 'exporter',
    subscription_tier subscription_tier NOT NULL DEFAULT 'basic',
    is_active BOOLEAN DEFAULT true,
    email_verified BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_login TIMESTAMP WITH TIME ZONE
);

-- Product Catalog
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(500) NOT NULL,
    description TEXT,
    brand VARCHAR(255),
    model VARCHAR(255),
    material_composition JSONB,
    dimensions JSONB, -- {length, width, height, weight}
    images JSONB, -- Array of image URLs
    metadata JSONB, -- Additional product attributes
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- HS Code Master Data
CREATE TABLE hs_codes (
    code VARCHAR(10) PRIMARY KEY, -- 6-digit base + country extensions
    description TEXT NOT NULL,
    parent_code VARCHAR(10),
    level INTEGER NOT NULL, -- 2, 4, 6, 8, 10 digit levels
    is_active BOOLEAN DEFAULT true,
    effective_date DATE,
    expiry_date DATE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```
```sql
-- Product Classifications
CREATE TABLE product_classifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    hs_code VARCHAR(10) NOT NULL REFERENCES hs_codes(code),
    confidence_score DECIMAL(5,4) NOT NULL, -- 0.0000 to 1.0000
    classification_method classification_method NOT NULL, -- 'ai', 'manual', 'hybrid'
    classified_by UUID REFERENCES users(id),
    reviewed_by UUID REFERENCES users(id),
    review_status review_status DEFAULT 'pending',
    review_notes TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Generated Documents
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    document_type document_type NOT NULL,
    template_id UUID REFERENCES document_templates(id),
    product_ids UUID[] NOT NULL, -- Array of product IDs
    destination_country CHAR(2) NOT NULL,
    document_data JSONB NOT NULL, -- All document fields
    file_path VARCHAR(500), -- S3 path to generated document
    digital_signature JSONB, -- Signature metadata
    status document_status DEFAULT 'draft',
    generated_at TIMESTAMP WITH TIME ZONE,
    expires_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Compliance Rules
CREATE TABLE compliance_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    country_code CHAR(2) NOT NULL,
    hs_code_pattern VARCHAR(20), -- Pattern matching for HS codes
    rule_type compliance_rule_type NOT NULL,
    rule_data JSONB NOT NULL, -- Rule conditions and actions
    severity severity_level NOT NULL DEFAULT 'medium',
    effective_date DATE NOT NULL,
    expiry_date DATE,
    source VARCHAR(255), -- Regulatory source
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Audit Trail
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    entity_type VARCHAR(50) NOT NULL, -- 'product', 'classification', 'document'
    entity_id UUID NOT NULL,
    action VARCHAR(50) NOT NULL, -- 'create', 'update', 'delete', 'classify'
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 2.2 Custom Types and Enums

```sql
-- Custom enum types
CREATE TYPE user_role AS ENUM ('exporter', 'admin', 'compliance_officer', 'viewer');
CREATE TYPE subscription_tier AS ENUM ('basic', 'professional', 'enterprise');
CREATE TYPE classification_method AS ENUM ('ai', 'manual', 'hybrid');
CREATE TYPE review_status AS ENUM ('pending', 'approved', 'rejected', 'needs_review');
CREATE TYPE document_type AS ENUM ('commercial_invoice', 'packing_list', 'certificate_of_origin', 'customs_declaration');
CREATE TYPE document_status AS ENUM ('draft', 'generated', 'signed', 'submitted', 'expired');
CREATE TYPE compliance_rule_type AS ENUM ('restriction', 'prohibition', 'license_required', 'duty_rate');
CREATE TYPE severity_level AS ENUM ('low', 'medium', 'high', 'critical');
```
### 2.3 Indexes and Performance Optimization

```sql
-- Primary indexes for performance
CREATE INDEX idx_products_user_id ON products(user_id);
CREATE INDEX idx_products_created_at ON products(created_at DESC);
CREATE INDEX idx_products_name_gin ON products USING gin(to_tsvector('english', name));

CREATE INDEX idx_classifications_product_id ON product_classifications(product_id);
CREATE INDEX idx_classifications_hs_code ON product_classifications(hs_code);
CREATE INDEX idx_classifications_confidence ON product_classifications(confidence_score DESC);
CREATE INDEX idx_classifications_status ON product_classifications(review_status);

CREATE INDEX idx_documents_user_id ON documents(user_id);
CREATE INDEX idx_documents_type ON documents(document_type);
CREATE INDEX idx_documents_status ON documents(status);
CREATE INDEX idx_documents_created_at ON documents(created_at DESC);

CREATE INDEX idx_compliance_rules_country ON compliance_rules(country_code);
CREATE INDEX idx_compliance_rules_hs_pattern ON compliance_rules(hs_code_pattern);
CREATE INDEX idx_compliance_rules_active ON compliance_rules(is_active) WHERE is_active = true;

CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at DESC);

-- Composite indexes for common queries
CREATE INDEX idx_products_user_updated ON products(user_id, updated_at DESC);
CREATE INDEX idx_classifications_product_active ON product_classifications(product_id, is_active) WHERE is_active = true;
CREATE INDEX idx_documents_user_type_status ON documents(user_id, document_type, status);
```

### 2.4 Data Retention Policies

#### Automated Data Lifecycle Management

```sql
-- Partition audit_logs by month for efficient archival
CREATE TABLE audit_logs_template (
    LIKE audit_logs INCLUDING ALL
) PARTITION BY RANGE (created_at);

-- Create monthly partitions (automated via cron job)
CREATE TABLE audit_logs_2026_02 PARTITION OF audit_logs_template
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

-- Retention policy implementation
CREATE OR REPLACE FUNCTION cleanup_old_data()
RETURNS void AS $$
BEGIN
    -- Archive audit logs older than 2 years to cold storage
    DELETE FROM audit_logs WHERE created_at < NOW() - INTERVAL '2 years';
    
    -- Archive expired documents older than 7 years
    UPDATE documents 
    SET file_path = archive_to_glacier(file_path)
    WHERE created_at < NOW() - INTERVAL '7 years' 
    AND status = 'expired';
    
    -- Clean up temporary classification attempts older than 30 days
    DELETE FROM product_classifications 
    WHERE review_status = 'pending' 
    AND created_at < NOW() - INTERVAL '30 days'
    AND confidence_score < 0.5;
END;
$$ LANGUAGE plpgsql;

-- Schedule cleanup job
SELECT cron.schedule('cleanup-old-data', '0 2 * * 0', 'SELECT cleanup_old_data();');
```
---

## 3. ML MODEL ARCHITECTURE

### 3.1 HS Code Classifier: Multi-Modal Architecture

#### Model Overview
The HS Code Classifier combines computer vision and natural language processing to achieve 95%+ accuracy on 6-digit HS code classification across 5000+ product categories.

```
Input Layer:
├── Image Input (224x224x3) → ResNet-50 Backbone → Feature Maps (2048-dim)
└── Text Input (Tokenized) → BERT-base-multilingual → Embeddings (768-dim)

Feature Fusion Layer:
├── Vision Features (2048) → Linear Projection → (512)
├── Text Features (768) → Linear Projection → (512)
└── Concatenation → (1024) → Dropout(0.3) → ReLU

Classification Head:
├── Linear(1024 → 2048) → BatchNorm → ReLU → Dropout(0.5)
├── Linear(2048 → 1024) → BatchNorm → ReLU → Dropout(0.3)
└── Linear(1024 → 5000) → Softmax → HS Code Probabilities
```

#### Vision Component: ResNet-50 with Attention
```python
class VisionEncoder(nn.Module):
    def __init__(self, pretrained=True):
        super().__init__()
        self.backbone = torchvision.models.resnet50(pretrained=pretrained)
        self.backbone.fc = nn.Identity()  # Remove final classification layer
        
        # Spatial attention mechanism
        self.attention = nn.Sequential(
            nn.Conv2d(2048, 512, 1),
            nn.ReLU(),
            nn.Conv2d(512, 1, 1),
            nn.Sigmoid()
        )
        
        self.global_pool = nn.AdaptiveAvgPool2d(1)
        
    def forward(self, x):
        # Extract feature maps
        features = self.backbone.conv1(x)
        features = self.backbone.bn1(features)
        features = self.backbone.relu(features)
        features = self.backbone.maxpool(features)
        
        features = self.backbone.layer1(features)
        features = self.backbone.layer2(features)
        features = self.backbone.layer3(features)
        features = self.backbone.layer4(features)  # [B, 2048, 7, 7]
        
        # Apply spatial attention
        attention_weights = self.attention(features)
        attended_features = features * attention_weights
        
        # Global average pooling
        pooled_features = self.global_pool(attended_features)
        return pooled_features.flatten(1)  # [B, 2048]
```

#### Text Component: Multilingual BERT
```python
class TextEncoder(nn.Module):
    def __init__(self, model_name='bert-base-multilingual-cased'):
        super().__init__()
        self.bert = AutoModel.from_pretrained(model_name)
        self.dropout = nn.Dropout(0.3)
        
    def forward(self, input_ids, attention_mask):
        outputs = self.bert(
            input_ids=input_ids,
            attention_mask=attention_mask
        )
        
        # Use [CLS] token representation
        cls_output = outputs.last_hidden_state[:, 0, :]  # [B, 768]
        return self.dropout(cls_output)
```
#### Complete Multi-Modal Model
```python
class HSCodeClassifier(nn.Module):
    def __init__(self, num_classes=5000):
        super().__init__()
        self.vision_encoder = VisionEncoder()
        self.text_encoder = TextEncoder()
        
        # Feature projection layers
        self.vision_proj = nn.Linear(2048, 512)
        self.text_proj = nn.Linear(768, 512)
        
        # Classification head
        self.classifier = nn.Sequential(
            nn.Linear(1024, 2048),
            nn.BatchNorm1d(2048),
            nn.ReLU(),
            nn.Dropout(0.5),
            
            nn.Linear(2048, 1024),
            nn.BatchNorm1d(1024),
            nn.ReLU(),
            nn.Dropout(0.3),
            
            nn.Linear(1024, num_classes)
        )
        
    def forward(self, images, input_ids, attention_mask):
        # Extract features
        vision_features = self.vision_encoder(images)
        text_features = self.text_encoder(input_ids, attention_mask)
        
        # Project to common dimension
        vision_proj = F.relu(self.vision_proj(vision_features))
        text_proj = F.relu(self.text_proj(text_features))
        
        # Concatenate and classify
        combined_features = torch.cat([vision_proj, text_proj], dim=1)
        logits = self.classifier(combined_features)
        
        return logits
```

### 3.2 Training Pipeline and Data Sources

#### Training Data Sources
1. **Indian Export Data**: 500K+ classified products from DGFT database
2. **International Trade Data**: UN Comtrade database with product descriptions
3. **E-commerce Catalogs**: Amazon, Flipkart product data with manual HS code annotation
4. **Customs Declarations**: Historical customs data (anonymized)
5. **Synthetic Data**: Generated product descriptions with known HS codes

#### Data Preprocessing Pipeline
```python
class HSCodeDataset(Dataset):
    def __init__(self, data_path, transform=None, tokenizer=None):
        self.data = pd.read_parquet(data_path)
        self.transform = transform or self.get_default_transform()
        self.tokenizer = tokenizer or AutoTokenizer.from_pretrained(
            'bert-base-multilingual-cased'
        )
        
    def get_default_transform(self):
        return transforms.Compose([
            transforms.Resize((224, 224)),
            transforms.RandomHorizontalFlip(p=0.5),
            transforms.RandomRotation(degrees=10),
            transforms.ColorJitter(brightness=0.2, contrast=0.2),
            transforms.ToTensor(),
            transforms.Normalize(
                mean=[0.485, 0.456, 0.406],
                std=[0.229, 0.224, 0.225]
            )
        ])
    
    def __getitem__(self, idx):
        row = self.data.iloc[idx]
        
        # Load and preprocess image
        image = Image.open(row['image_path']).convert('RGB')
        image = self.transform(image)
        
        # Tokenize text
        text = f"{row['name']} {row['description']} {row['material']}"
        encoding = self.tokenizer(
            text,
            truncation=True,
            padding='max_length',
            max_length=512,
            return_tensors='pt'
        )
        
        return {
            'image': image,
            'input_ids': encoding['input_ids'].squeeze(),
            'attention_mask': encoding['attention_mask'].squeeze(),
            'hs_code': torch.tensor(row['hs_code_idx'], dtype=torch.long)
        }
```
#### Training Configuration
```python
# Training hyperparameters
TRAINING_CONFIG = {
    'batch_size': 32,
    'learning_rate': 2e-5,
    'weight_decay': 0.01,
    'epochs': 50,
    'warmup_steps': 1000,
    'gradient_clip_norm': 1.0,
    'label_smoothing': 0.1,
    'focal_loss_alpha': 0.25,
    'focal_loss_gamma': 2.0
}

# Loss function with class balancing
class FocalLoss(nn.Module):
    def __init__(self, alpha=0.25, gamma=2.0, num_classes=5000):
        super().__init__()
        self.alpha = alpha
        self.gamma = gamma
        self.num_classes = num_classes
        
    def forward(self, inputs, targets):
        ce_loss = F.cross_entropy(inputs, targets, reduction='none')
        pt = torch.exp(-ce_loss)
        focal_loss = self.alpha * (1-pt)**self.gamma * ce_loss
        return focal_loss.mean()

# Training loop with mixed precision
def train_model(model, train_loader, val_loader, config):
    optimizer = AdamW(model.parameters(), lr=config['learning_rate'])
    scheduler = get_cosine_schedule_with_warmup(
        optimizer, 
        num_warmup_steps=config['warmup_steps'],
        num_training_steps=len(train_loader) * config['epochs']
    )
    
    scaler = GradScaler()  # Mixed precision training
    criterion = FocalLoss()
    
    for epoch in range(config['epochs']):
        model.train()
        total_loss = 0
        
        for batch in tqdm(train_loader):
            optimizer.zero_grad()
            
            with autocast():
                outputs = model(
                    batch['image'].cuda(),
                    batch['input_ids'].cuda(),
                    batch['attention_mask'].cuda()
                )
                loss = criterion(outputs, batch['hs_code'].cuda())
            
            scaler.scale(loss).backward()
            scaler.unscale_(optimizer)
            torch.nn.utils.clip_grad_norm_(model.parameters(), config['gradient_clip_norm'])
            
            scaler.step(optimizer)
            scaler.update()
            scheduler.step()
            
            total_loss += loss.item()
        
        # Validation
        val_accuracy = evaluate_model(model, val_loader)
        print(f"Epoch {epoch}: Loss={total_loss/len(train_loader):.4f}, Val Acc={val_accuracy:.4f}")
```

### 3.3 Model Versioning and Deployment Strategy

#### Model Registry and Versioning
```python
# MLflow model tracking
import mlflow
import mlflow.pytorch

class ModelRegistry:
    def __init__(self, registry_uri="s3://borderpass-ml-models"):
        mlflow.set_tracking_uri(registry_uri)
        
    def log_model(self, model, metrics, artifacts):
        with mlflow.start_run():
            # Log metrics
            for key, value in metrics.items():
                mlflow.log_metric(key, value)
            
            # Log model
            mlflow.pytorch.log_model(
                model, 
                "hs_classifier",
                registered_model_name="hs-code-classifier"
            )
            
            # Log artifacts
            for artifact in artifacts:
                mlflow.log_artifact(artifact)
    
    def load_model(self, version="latest"):
        model_uri = f"models:/hs-code-classifier/{version}"
        return mlflow.pytorch.load_model(model_uri)
```
#### Model Deployment with TensorRT Optimization
```python
# TensorRT optimization for inference
import torch_tensorrt

class OptimizedHSClassifier:
    def __init__(self, model_path, use_tensorrt=True):
        self.model = torch.jit.load(model_path)
        
        if use_tensorrt:
            self.model = torch_tensorrt.compile(
                self.model,
                inputs=[
                    torch_tensorrt.Input((1, 3, 224, 224)),  # Image
                    torch_tensorrt.Input((1, 512), dtype=torch.int32),  # Input IDs
                    torch_tensorrt.Input((1, 512), dtype=torch.int32),  # Attention mask
                ],
                enabled_precisions={torch.half},  # FP16 precision
                workspace_size=1 << 22  # 4GB workspace
            )
    
    def predict(self, image, text):
        with torch.no_grad():
            logits = self.model(image, text['input_ids'], text['attention_mask'])
            probabilities = F.softmax(logits, dim=1)
            confidence, predicted_class = torch.max(probabilities, 1)
            
        return {
            'hs_code': self.idx_to_hs_code[predicted_class.item()],
            'confidence': confidence.item(),
            'top_5_predictions': self.get_top_k_predictions(probabilities, k=5)
        }
```

### 3.4 Accuracy Targets and Evaluation Metrics

#### Performance Benchmarks
- **Overall Accuracy**: 95%+ on 6-digit HS codes
- **Top-3 Accuracy**: 98%+ (correct HS code in top 3 predictions)
- **Confidence Calibration**: 90%+ of high-confidence predictions (>0.9) are correct
- **Inference Speed**: <100ms per classification on GPU
- **Batch Processing**: 1000 products in <10 minutes

#### Evaluation Framework
```python
def evaluate_model_comprehensive(model, test_loader, hs_code_mapping):
    model.eval()
    all_predictions = []
    all_targets = []
    all_confidences = []
    
    with torch.no_grad():
        for batch in test_loader:
            outputs = model(
                batch['image'].cuda(),
                batch['input_ids'].cuda(),
                batch['attention_mask'].cuda()
            )
            
            probabilities = F.softmax(outputs, dim=1)
            confidences, predictions = torch.max(probabilities, 1)
            
            all_predictions.extend(predictions.cpu().numpy())
            all_targets.extend(batch['hs_code'].numpy())
            all_confidences.extend(confidences.cpu().numpy())
    
    # Calculate metrics
    accuracy = accuracy_score(all_targets, all_predictions)
    top3_accuracy = top_k_accuracy_score(all_targets, all_predictions, k=3)
    
    # Confidence calibration
    high_conf_mask = np.array(all_confidences) > 0.9
    high_conf_accuracy = accuracy_score(
        np.array(all_targets)[high_conf_mask],
        np.array(all_predictions)[high_conf_mask]
    )
    
    # Per-category analysis
    category_report = classification_report(
        all_targets, all_predictions, 
        target_names=[hs_code_mapping[i] for i in range(len(hs_code_mapping))]
    )
    
    return {
        'overall_accuracy': accuracy,
        'top3_accuracy': top3_accuracy,
        'high_confidence_accuracy': high_conf_accuracy,
        'category_report': category_report
    }
```

---

## 4. API DESIGN

### 4.1 RESTful API Endpoints

#### Authentication Endpoints
```python
# Authentication and user management
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/refresh
POST /api/v1/auth/logout
GET  /api/v1/auth/profile
PUT  /api/v1/auth/profile
```
#### Core API Endpoints
```python
# Product Classification
POST /api/v1/classify/single
POST /api/v1/classify/batch
GET  /api/v1/classify/history/{product_id}
PUT  /api/v1/classify/{classification_id}/review

# Document Generation
POST /api/v1/documents/generate
GET  /api/v1/documents/{document_id}
GET  /api/v1/documents/templates
POST /api/v1/documents/templates
PUT  /api/v1/documents/{document_id}/sign

# Compliance Checking
POST /api/v1/compliance/check
GET  /api/v1/compliance/rules/{country_code}
GET  /api/v1/compliance/alerts
POST /api/v1/compliance/validate-shipment

# Route Optimization
POST /api/v1/routing/optimize
GET  /api/v1/routing/fta-benefits
POST /api/v1/routing/calculate-duties
GET  /api/v1/routing/carriers
```

### 4.2 Request/Response Formats

#### Classification API
```python
# POST /api/v1/classify/single
{
  "product": {
    "name": "Cotton T-Shirt",
    "description": "100% cotton casual wear t-shirt",
    "images": ["base64_encoded_image_1", "base64_encoded_image_2"],
    "material": "100% Cotton",
    "brand": "ExampleBrand",
    "weight": 200,
    "dimensions": {"length": 70, "width": 50, "height": 1}
  },
  "options": {
    "confidence_threshold": 0.8,
    "return_alternatives": true,
    "require_review": false
  }
}

# Response
{
  "classification_id": "uuid-string",
  "hs_code": "6109.10.00",
  "description": "T-shirts, singlets and other vests, knitted or crocheted, of cotton",
  "confidence": 0.94,
  "classification_method": "ai",
  "alternatives": [
    {"hs_code": "6109.90.00", "confidence": 0.78, "description": "..."},
    {"hs_code": "6110.20.00", "confidence": 0.65, "description": "..."}
  ],
  "requires_review": false,
  "processing_time_ms": 245,
  "created_at": "2026-02-02T10:30:00Z"
}
```

#### Document Generation API
```python
# POST /api/v1/documents/generate
{
  "document_type": "commercial_invoice",
  "products": [
    {
      "product_id": "uuid-string",
      "quantity": 100,
      "unit_price": 15.50,
      "currency": "USD"
    }
  ],
  "shipment_details": {
    "destination_country": "US",
    "incoterm": "FOB",
    "port_of_loading": "INNSA",
    "port_of_discharge": "USLAX"
  },
  "buyer_details": {
    "name": "ABC Import Corp",
    "address": "123 Main St, Los Angeles, CA 90210",
    "tax_id": "12-3456789"
  },
  "template_id": "uuid-string"
}

# Response
{
  "document_id": "uuid-string",
  "document_type": "commercial_invoice",
  "status": "generated",
  "file_url": "https://s3.amazonaws.com/borderpass-docs/invoice_123.pdf",
  "metadata": {
    "total_value": 1550.00,
    "currency": "USD",
    "total_weight": 20.0,
    "package_count": 2
  },
  "expires_at": "2026-05-02T10:30:00Z",
  "created_at": "2026-02-02T10:30:00Z"
}
```

### 4.3 Authentication and Authorization

#### JWT Token Structure
```python
# JWT Payload
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "role": "exporter",
  "subscription_tier": "professional",
  "permissions": [
    "classify:create",
    "documents:generate",
    "compliance:check"
  ],
  "iat": 1643723400,
  "exp": 1643809800,
  "iss": "borderpass-api"
}

# FastAPI Authentication Implementation
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer
import jwt

security = HTTPBearer()

async def get_current_user(token: str = Depends(security)):
    try:
        payload = jwt.decode(
            token.credentials, 
            settings.JWT_SECRET_KEY, 
            algorithms=[settings.JWT_ALGORITHM]
        )
        user_id = payload.get("sub")
        if user_id is None:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid authentication credentials"
            )
        return await get_user_by_id(user_id)
    except jwt.PyJWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials"
        )
```
### 4.4 Rate Limiting Strategy

```python
# Redis-based rate limiting
from fastapi import Request
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)

# Tiered rate limits based on subscription
RATE_LIMITS = {
    "basic": "100/hour",
    "professional": "1000/hour", 
    "enterprise": "10000/hour"
}

@limiter.limit("1000/hour")  # Default limit
async def classify_product(request: Request, user: User = Depends(get_current_user)):
    # Apply user-specific rate limit
    user_limit = RATE_LIMITS.get(user.subscription_tier, "100/hour")
    
    # Custom rate limiting logic
    redis_key = f"rate_limit:{user.id}:{datetime.now().hour}"
    current_count = await redis.get(redis_key) or 0
    
    if int(current_count) >= get_hourly_limit(user.subscription_tier):
        raise HTTPException(
            status_code=429,
            detail="Rate limit exceeded for your subscription tier"
        )
    
    await redis.incr(redis_key)
    await redis.expire(redis_key, 3600)  # 1 hour expiry
    
    # Process classification request
    return await process_classification(request)
```

---

## 5. FRONTEND DESIGN

### 5.1 User Flow Architecture

#### Primary User Journey: Upload → Classify → Review → Generate → Download
```
1. Product Upload
   ├── Drag & Drop Interface
   ├── Bulk CSV Import
   ├── Image Upload (Multiple)
   └── Product Details Form

2. AI Classification
   ├── Real-time Processing Indicator
   ├── Confidence Score Display
   ├── Alternative Suggestions
   └── Manual Override Option

3. Review & Approval
   ├── Classification Results Grid
   ├── Bulk Approval Actions
   ├── Expert Review Queue
   └── Audit Trail View

4. Document Generation
   ├── Template Selection
   ├── Shipment Details Form
   ├── Buyer Information
   └── Preview & Customize

5. Download & Export
   ├── PDF Generation
   ├── Digital Signature
   ├── Batch Download
   └── API Integration
```

### 5.2 React Component Architecture

#### Component Hierarchy
```
App
├── AuthProvider
├── Router
│   ├── PublicRoutes
│   │   ├── LoginPage
│   │   ├── RegisterPage
│   │   └── LandingPage
│   └── PrivateRoutes
│       ├── DashboardLayout
│       │   ├── Sidebar
│       │   ├── Header
│       │   └── MainContent
│       ├── ProductsModule
│       │   ├── ProductList
│       │   ├── ProductUpload
│       │   ├── ClassificationReview
│       │   └── ProductDetails
│       ├── DocumentsModule
│       │   ├── DocumentGenerator
│       │   ├── DocumentList
│       │   ├── TemplateManager
│       │   └── DocumentPreview
│       ├── ComplianceModule
│       │   ├── ComplianceChecker
│       │   ├── RegulatoryAlerts
│       │   └── ComplianceReports
│       └── SettingsModule
│           ├── UserProfile
│           ├── APIKeys
│           └── Notifications
```
#### Key Component Implementations

```typescript
// Product Classification Component
interface ClassificationResult {
  id: string;
  hsCode: string;
  confidence: number;
  description: string;
  alternatives: Array<{
    hsCode: string;
    confidence: number;
    description: string;
  }>;
  requiresReview: boolean;
}

const ProductClassifier: React.FC = () => {
  const [products, setProducts] = useState<Product[]>([]);
  const [classifications, setClassifications] = useState<ClassificationResult[]>([]);
  const [isProcessing, setIsProcessing] = useState(false);
  
  const handleBatchClassification = async (productIds: string[]) => {
    setIsProcessing(true);
    try {
      const response = await api.post('/classify/batch', {
        product_ids: productIds,
        options: { confidence_threshold: 0.8 }
      });
      
      setClassifications(response.data.results);
      
      // Update Redux store
      dispatch(updateClassifications(response.data.results));
    } catch (error) {
      toast.error('Classification failed. Please try again.');
    } finally {
      setIsProcessing(false);
    }
  };

  return (
    <div className="classification-container">
      <ProductUploadZone onUpload={handleProductUpload} />
      <ClassificationResults 
        results={classifications}
        onReview={handleReviewClassification}
        onApprove={handleApproveClassification}
      />
      <BatchActions 
        selectedProducts={selectedProducts}
        onBatchClassify={handleBatchClassification}
      />
    </div>
  );
};

// Document Generator Component
const DocumentGenerator: React.FC = () => {
  const [selectedProducts, setSelectedProducts] = useState<Product[]>([]);
  const [documentType, setDocumentType] = useState<DocumentType>('commercial_invoice');
  const [shipmentDetails, setShipmentDetails] = useState<ShipmentDetails>({});
  
  const handleGenerateDocument = async () => {
    const payload = {
      document_type: documentType,
      products: selectedProducts.map(p => ({
        product_id: p.id,
        quantity: p.quantity,
        unit_price: p.unitPrice,
        currency: 'USD'
      })),
      shipment_details: shipmentDetails
    };
    
    try {
      const response = await api.post('/documents/generate', payload);
      
      // Show success notification with download link
      toast.success(
        <DocumentGeneratedNotification 
          documentId={response.data.document_id}
          downloadUrl={response.data.file_url}
        />
      );
    } catch (error) {
      toast.error('Document generation failed');
    }
  };

  return (
    <DocumentGeneratorForm
      products={selectedProducts}
      documentType={documentType}
      shipmentDetails={shipmentDetails}
      onGenerate={handleGenerateDocument}
    />
  );
};
```

### 5.3 State Management with Redux Toolkit

```typescript
// Store configuration
import { configureStore } from '@reduxjs/toolkit';
import authSlice from './slices/authSlice';
import productsSlice from './slices/productsSlice';
import classificationsSlice from './slices/classificationsSlice';
import documentsSlice from './slices/documentsSlice';

export const store = configureStore({
  reducer: {
    auth: authSlice,
    products: productsSlice,
    classifications: classificationsSlice,
    documents: documentsSlice,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: {
        ignoredActions: ['persist/PERSIST'],
      },
    }),
});

// Classifications slice
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

export const classifyProducts = createAsyncThunk(
  'classifications/classifyProducts',
  async (productIds: string[], { rejectWithValue }) => {
    try {
      const response = await api.post('/classify/batch', {
        product_ids: productIds
      });
      return response.data;
    } catch (error) {
      return rejectWithValue(error.response.data);
    }
  }
);

const classificationsSlice = createSlice({
  name: 'classifications',
  initialState: {
    items: [],
    loading: false,
    error: null,
  },
  reducers: {
    updateClassification: (state, action) => {
      const index = state.items.findIndex(
        item => item.id === action.payload.id
      );
      if (index !== -1) {
        state.items[index] = action.payload;
      }
    },
    approveClassification: (state, action) => {
      const classification = state.items.find(
        item => item.id === action.payload.id
      );
      if (classification) {
        classification.status = 'approved';
        classification.reviewedAt = new Date().toISOString();
      }
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(classifyProducts.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(classifyProducts.fulfilled, (state, action) => {
        state.loading = false;
        state.items = action.payload.results;
      })
      .addCase(classifyProducts.rejected, (state, action) => {
        state.loading = false;
        state.error = action.payload;
      });
  },
});
```
---

## 6. DEPLOYMENT ARCHITECTURE

### 6.1 AWS Infrastructure Design

#### High-Level AWS Architecture
```
Internet Gateway
    ↓
Application Load Balancer (ALB)
    ↓
┌─────────────────────────────────────────────────────────────┐
│                    VPC (10.0.0.0/16)                       │
│                                                             │
│  ┌─────────────────┐    ┌─────────────────┐                │
│  │  Public Subnet  │    │  Public Subnet  │                │
│  │   (10.0.1.0/24) │    │   (10.0.2.0/24) │                │
│  │      AZ-1a      │    │      AZ-1b      │                │
│  │                 │    │                 │                │
│  │   NAT Gateway   │    │   NAT Gateway   │                │
│  └─────────────────┘    └─────────────────┘                │
│           │                       │                        │
│  ┌─────────────────┐    ┌─────────────────┐                │
│  │ Private Subnet  │    │ Private Subnet  │                │
│  │  (10.0.3.0/24)  │    │  (10.0.4.0/24)  │                │
│  │      AZ-1a      │    │      AZ-1b      │                │
│  │                 │    │                 │                │
│  │  ECS Cluster    │    │  ECS Cluster    │                │
│  │  (API Services) │    │  (API Services) │                │
│  └─────────────────┘    └─────────────────┘                │
│           │                       │                        │
│  ┌─────────────────┐    ┌─────────────────┐                │
│  │ Private Subnet  │    │ Private Subnet  │                │
│  │  (10.0.5.0/24)  │    │  (10.0.6.0/24)  │                │
│  │      AZ-1a      │    │      AZ-1b      │                │
│  │                 │    │                 │                │
│  │   RDS Primary   │    │  RDS Standby    │                │
│  │   ElastiCache   │    │  ElastiCache    │                │
│  └─────────────────┘    └─────────────────┘                │
└─────────────────────────────────────────────────────────────┘
```

#### ECS Service Configuration
```yaml
# docker-compose.yml for local development
version: '3.8'
services:
  api-gateway:
    build: ./services/api-gateway
    ports:
      - "8000:8000"
    environment:
      - JWT_SECRET_KEY=${JWT_SECRET_KEY}
      - DATABASE_URL=${DATABASE_URL}
    depends_on:
      - postgres
      - redis

  classification-service:
    build: ./services/classification
    environment:
      - MODEL_PATH=/models/hs_classifier.pt
      - REDIS_URL=${REDIS_URL}
    volumes:
      - ./models:/models
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  document-service:
    build: ./services/document-generator
    environment:
      - S3_BUCKET=${S3_BUCKET}
      - AWS_REGION=${AWS_REGION}
    volumes:
      - ./templates:/templates

  postgres:
    image: postgres:14
    environment:
      - POSTGRES_DB=borderpass
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### 6.2 Docker Containerization

#### Multi-stage Dockerfile for API Services
```dockerfile
# Base image with Python and CUDA support
FROM nvidia/cuda:11.8-devel-ubuntu20.04 as base

# Install system dependencies
RUN apt-get update && apt-get install -y \
    python3.9 \
    python3-pip \
    python3-dev \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy requirements and install Python dependencies
COPY requirements.txt .
RUN pip3 install --no-cache-dir -r requirements.txt

# Production stage
FROM base as production

# Copy application code
COPY . .

# Create non-root user for security
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Expose port
EXPOSE 8000

# Start application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

#### ML Model Service Dockerfile
```dockerfile
FROM pytorch/pytorch:1.13.1-cuda11.6-cudnn8-runtime

WORKDIR /app

# Install additional dependencies
RUN pip install fastapi uvicorn transformers pillow

# Copy model files
COPY models/ /app/models/
COPY src/ /app/src/

# Set environment variables
ENV MODEL_PATH=/app/models/hs_classifier.pt
ENV TOKENIZER_PATH=/app/models/tokenizer/
ENV DEVICE=cuda

# Expose port
EXPOSE 8001

# Start model service
CMD ["uvicorn", "src.model_service:app", "--host", "0.0.0.0", "--port", "8001"]
```
### 6.3 CI/CD Pipeline with GitHub Actions

```yaml
# .github/workflows/deploy.yml
name: Deploy BorderPass AI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  AWS_REGION: ap-south-1
  ECR_REPOSITORY: borderpass-ai
  ECS_SERVICE: borderpass-api
  ECS_CLUSTER: borderpass-cluster

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: test_db
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-cov
    
    - name: Run tests
      run: |
        pytest tests/ --cov=src --cov-report=xml
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3

  build-and-deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ${{ env.AWS_REGION }}

    - name: Login to Amazon ECR
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v1

    - name: Build and push Docker images
      env:
        ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        IMAGE_TAG: ${{ github.sha }}
      run: |
        # Build API Gateway
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:api-gateway-$IMAGE_TAG ./services/api-gateway
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:api-gateway-$IMAGE_TAG
        
        # Build Classification Service
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:classification-$IMAGE_TAG ./services/classification
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:classification-$IMAGE_TAG
        
        # Build Document Service
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:document-$IMAGE_TAG ./services/document-generator
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:document-$IMAGE_TAG

    - name: Deploy to ECS
      run: |
        # Update ECS service with new image
        aws ecs update-service \
          --cluster $ECS_CLUSTER \
          --service $ECS_SERVICE \
          --force-new-deployment

    - name: Wait for deployment
      run: |
        aws ecs wait services-stable \
          --cluster $ECS_CLUSTER \
          --services $ECS_SERVICE
```

### 6.4 Monitoring and Observability

#### CloudWatch and Prometheus Configuration
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

scrape_configs:
  - job_name: 'borderpass-api'
    static_configs:
      - targets: ['api-gateway:8000', 'classification-service:8001']
    metrics_path: /metrics
    scrape_interval: 10s

  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']

  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

#### Application Metrics Collection
```python
# metrics.py - Prometheus metrics for FastAPI
from prometheus_client import Counter, Histogram, Gauge, generate_latest
from fastapi import FastAPI, Response
import time

# Define metrics
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status_code']
)

REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration',
    ['method', 'endpoint']
)

CLASSIFICATION_ACCURACY = Gauge(
    'ml_classification_accuracy',
    'Current ML model accuracy'
)

ACTIVE_USERS = Gauge(
    'active_users_total',
    'Number of active users'
)

# Middleware for metrics collection
@app.middleware("http")
async def metrics_middleware(request, call_next):
    start_time = time.time()
    
    response = await call_next(request)
    
    # Record metrics
    REQUEST_COUNT.labels(
        method=request.method,
        endpoint=request.url.path,
        status_code=response.status_code
    ).inc()
    
    REQUEST_DURATION.labels(
        method=request.method,
        endpoint=request.url.path
    ).observe(time.time() - start_time)
    
    return response

# Metrics endpoint
@app.get("/metrics")
async def get_metrics():
    return Response(
        generate_latest(),
        media_type="text/plain"
    )
```
---

## 7. SECURITY DESIGN

### 7.1 Data Encryption Strategy

#### Encryption at Rest
```python
# Database encryption configuration
# PostgreSQL with TDE (Transparent Data Encryption)
DATABASE_CONFIG = {
    'host': 'borderpass-db.cluster-xyz.ap-south-1.rds.amazonaws.com',
    'port': 5432,
    'database': 'borderpass',
    'sslmode': 'require',
    'sslcert': '/certs/client-cert.pem',
    'sslkey': '/certs/client-key.pem',
    'sslrootcert': '/certs/ca-cert.pem'
}

# S3 encryption for document storage
import boto3
from botocore.config import Config

s3_client = boto3.client(
    's3',
    config=Config(
        region_name='ap-south-1',
        signature_version='s3v4'
    )
)

def upload_encrypted_document(file_data, bucket, key):
    """Upload document with server-side encryption"""
    return s3_client.put_object(
        Bucket=bucket,
        Key=key,
        Body=file_data,
        ServerSideEncryption='aws:kms',
        SSEKMSKeyId='arn:aws:kms:ap-south-1:account:key/key-id',
        Metadata={
            'content-type': 'application/pdf',
            'encrypted': 'true'
        }
    )
```

#### Encryption in Transit
```python
# TLS configuration for FastAPI
import ssl
from fastapi import FastAPI
import uvicorn

app = FastAPI()

# TLS context configuration
ssl_context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ssl_context.load_cert_chain('/certs/server.crt', '/certs/server.key')
ssl_context.set_ciphers('ECDHE+AESGCM:ECDHE+CHACHA20:DHE+AESGCM:DHE+CHACHA20:!aNULL:!MD5:!DSS')

if __name__ == "__main__":
    uvicorn.run(
        app,
        host="0.0.0.0",
        port=443,
        ssl_context=ssl_context,
        ssl_version=ssl.PROTOCOL_TLS_SERVER
    )
```

### 7.2 PII Handling and GDPR Compliance

#### Data Classification and Protection
```python
from cryptography.fernet import Fernet
from typing import Optional
import hashlib

class PIIProtection:
    def __init__(self, encryption_key: bytes):
        self.cipher = Fernet(encryption_key)
    
    def encrypt_pii(self, data: str) -> str:
        """Encrypt personally identifiable information"""
        return self.cipher.encrypt(data.encode()).decode()
    
    def decrypt_pii(self, encrypted_data: str) -> str:
        """Decrypt PII data"""
        return self.cipher.decrypt(encrypted_data.encode()).decode()
    
    def hash_identifier(self, identifier: str) -> str:
        """Create irreversible hash for analytics"""
        return hashlib.sha256(identifier.encode()).hexdigest()

# GDPR compliance utilities
class GDPRCompliance:
    @staticmethod
    async def anonymize_user_data(user_id: str):
        """Anonymize user data while preserving analytics"""
        # Replace PII with anonymized identifiers
        await db.execute("""
            UPDATE users 
            SET 
                email = 'anonymized_' || id,
                first_name = 'Anonymous',
                last_name = 'User',
                phone = NULL,
                updated_at = NOW()
            WHERE id = $1
        """, user_id)
    
    @staticmethod
    async def export_user_data(user_id: str) -> dict:
        """Export all user data for GDPR data portability"""
        user_data = await db.fetch_one(
            "SELECT * FROM users WHERE id = $1", user_id
        )
        
        classifications = await db.fetch_all(
            "SELECT * FROM product_classifications WHERE user_id = $1", user_id
        )
        
        documents = await db.fetch_all(
            "SELECT * FROM documents WHERE user_id = $1", user_id
        )
        
        return {
            'user_profile': dict(user_data),
            'classifications': [dict(c) for c in classifications],
            'documents': [dict(d) for d in documents]
        }
```

### 7.3 API Security Implementation

#### Web Application Firewall (WAF) Rules
```json
{
  "Rules": [
    {
      "Name": "RateLimitRule",
      "Priority": 1,
      "Statement": {
        "RateBasedStatement": {
          "Limit": 2000,
          "AggregateKeyType": "IP"
        }
      },
      "Action": {
        "Block": {}
      }
    },
    {
      "Name": "SQLInjectionRule",
      "Priority": 2,
      "Statement": {
        "ManagedRuleGroupStatement": {
          "VendorName": "AWS",
          "Name": "AWSManagedRulesKnownBadInputsRuleSet"
        }
      },
      "Action": {
        "Block": {}
      }
    },
    {
      "Name": "XSSProtectionRule",
      "Priority": 3,
      "Statement": {
        "ManagedRuleGroupStatement": {
          "VendorName": "AWS",
          "Name": "AWSManagedRulesCommonRuleSet"
        }
      },
      "Action": {
        "Block": {}
      }
    }
  ]
}
```

#### Input Validation and Sanitization
```python
from pydantic import BaseModel, validator, Field
from typing import List, Optional
import re

class ProductInput(BaseModel):
    name: str = Field(..., min_length=1, max_length=500)
    description: Optional[str] = Field(None, max_length=2000)
    images: List[str] = Field(..., max_items=10)
    material: Optional[str] = Field(None, max_length=200)
    
    @validator('name')
    def validate_name(cls, v):
        # Remove potentially harmful characters
        sanitized = re.sub(r'[<>"\']', '', v)
        if not sanitized.strip():
            raise ValueError('Product name cannot be empty')
        return sanitized.strip()
    
    @validator('images')
    def validate_images(cls, v):
        for image in v:
            # Validate base64 format
            if not re.match(r'^data:image/(jpeg|jpg|png);base64,', image):
                raise ValueError('Invalid image format')
        return v

# Security headers middleware
@app.middleware("http")
async def security_headers(request, call_next):
    response = await call_next(request)
    
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    
    return response
```

---

## 8. SCALABILITY CONSIDERATIONS

### 8.1 Horizontal Scaling Strategy

#### Auto-scaling Configuration
```yaml
# ECS Auto Scaling
Resources:
  AutoScalingTarget:
    Type: AWS::ApplicationAutoScaling::ScalableTarget
    Properties:
      MaxCapacity: 50
      MinCapacity: 2
      ResourceId: !Sub service/${ECSCluster}/${ECSService}
      RoleARN: !GetAtt ApplicationAutoScalingRole.Arn
      ScalableDimension: ecs:service:DesiredCount
      ServiceNamespace: ecs

  CPUScalingPolicy:
    Type: AWS::ApplicationAutoScaling::ScalingPolicy
    Properties:
      PolicyName: CPUScalingPolicy
      PolicyType: TargetTrackingScaling
      ScalingTargetId: !Ref AutoScalingTarget
      TargetTrackingScalingPolicyConfiguration:
        PredefinedMetricSpecification:
          PredefinedMetricType: ECSServiceAverageCPUUtilization
        TargetValue: 70.0
        ScaleOutCooldown: 300
        ScaleInCooldown: 300
```
### 8.2 Model Serving Optimization

#### TensorRT Optimization for GPU Inference
```python
import tensorrt as trt
import torch
import torch_tensorrt

class OptimizedModelServer:
    def __init__(self, model_path: str):
        self.logger = trt.Logger(trt.Logger.WARNING)
        self.model = self.load_optimized_model(model_path)
        self.batch_size = 32
        
    def load_optimized_model(self, model_path: str):
        """Load and optimize model with TensorRT"""
        # Load PyTorch model
        model = torch.jit.load(model_path)
        model.eval()
        
        # Compile with TensorRT
        optimized_model = torch_tensorrt.compile(
            model,
            inputs=[
                torch_tensorrt.Input((self.batch_size, 3, 224, 224)),  # Images
                torch_tensorrt.Input((self.batch_size, 512), dtype=torch.int32),  # Input IDs
                torch_tensorrt.Input((self.batch_size, 512), dtype=torch.int32),  # Attention mask
            ],
            enabled_precisions={torch.half},  # FP16 for faster inference
            workspace_size=1 << 22,  # 4GB workspace
            min_block_size=1,
            max_batch_size=self.batch_size
        )
        
        return optimized_model
    
    async def batch_inference(self, batch_data):
        """Process batch of products for classification"""
        with torch.no_grad():
            images = torch.stack([item['image'] for item in batch_data])
            input_ids = torch.stack([item['input_ids'] for item in batch_data])
            attention_masks = torch.stack([item['attention_mask'] for item in batch_data])
            
            # GPU inference
            logits = self.model(
                images.cuda().half(),
                input_ids.cuda(),
                attention_masks.cuda()
            )
            
            probabilities = torch.softmax(logits, dim=1)
            confidences, predictions = torch.max(probabilities, 1)
            
            return {
                'predictions': predictions.cpu().numpy(),
                'confidences': confidences.cpu().numpy(),
                'processing_time': time.time() - start_time
            }
```

### 8.3 Caching Strategy with Redis

#### Multi-level Caching Implementation
```python
import redis
import json
from typing import Optional, Any
import hashlib

class CacheManager:
    def __init__(self, redis_url: str):
        self.redis_client = redis.from_url(redis_url)
        self.default_ttl = 3600  # 1 hour
        
    def _generate_key(self, prefix: str, identifier: str) -> str:
        """Generate consistent cache key"""
        return f"{prefix}:{hashlib.md5(identifier.encode()).hexdigest()}"
    
    async def cache_classification(self, product_hash: str, result: dict, ttl: int = 86400):
        """Cache classification result for 24 hours"""
        key = self._generate_key("classification", product_hash)
        await self.redis_client.setex(
            key, 
            ttl, 
            json.dumps(result)
        )
    
    async def get_cached_classification(self, product_hash: str) -> Optional[dict]:
        """Retrieve cached classification"""
        key = self._generate_key("classification", product_hash)
        cached_result = await self.redis_client.get(key)
        
        if cached_result:
            return json.loads(cached_result)
        return None
    
    async def cache_regulatory_data(self, country_code: str, hs_code: str, data: dict):
        """Cache regulatory compliance data"""
        key = self._generate_key("compliance", f"{country_code}:{hs_code}")
        await self.redis_client.setex(
            key,
            7200,  # 2 hours TTL
            json.dumps(data)
        )
    
    async def invalidate_pattern(self, pattern: str):
        """Invalidate cache entries matching pattern"""
        keys = await self.redis_client.keys(pattern)
        if keys:
            await self.redis_client.delete(*keys)

# Usage in classification service
class ClassificationService:
    def __init__(self, cache_manager: CacheManager):
        self.cache = cache_manager
        self.model = OptimizedModelServer("models/hs_classifier.pt")
    
    async def classify_product(self, product_data: dict) -> dict:
        # Generate product hash for caching
        product_hash = self._hash_product(product_data)
        
        # Check cache first
        cached_result = await self.cache.get_cached_classification(product_hash)
        if cached_result:
            cached_result['cache_hit'] = True
            return cached_result
        
        # Perform ML inference
        result = await self.model.classify(product_data)
        
        # Cache result
        await self.cache.cache_classification(product_hash, result)
        
        result['cache_hit'] = False
        return result
```

### 8.4 Database Sharding for 1M+ Products

#### Horizontal Partitioning Strategy
```sql
-- Partition products table by user_id hash
CREATE TABLE products_shard_0 (
    LIKE products INCLUDING ALL,
    CONSTRAINT products_shard_0_check CHECK (hashtext(user_id::text) % 4 = 0)
) INHERITS (products);

CREATE TABLE products_shard_1 (
    LIKE products INCLUDING ALL,
    CONSTRAINT products_shard_1_check CHECK (hashtext(user_id::text) % 4 = 1)
) INHERITS (products);

CREATE TABLE products_shard_2 (
    LIKE products INCLUDING ALL,
    CONSTRAINT products_shard_2_check CHECK (hashtext(user_id::text) % 4 = 2)
) INHERITS (products);

CREATE TABLE products_shard_3 (
    LIKE products INCLUDING ALL,
    CONSTRAINT products_shard_3_check CHECK (hashtext(user_id::text) % 4 = 3)
) INHERITS (products);

-- Create indexes on each shard
CREATE INDEX idx_products_shard_0_user_id ON products_shard_0(user_id);
CREATE INDEX idx_products_shard_1_user_id ON products_shard_1(user_id);
CREATE INDEX idx_products_shard_2_user_id ON products_shard_2(user_id);
CREATE INDEX idx_products_shard_3_user_id ON products_shard_3(user_id);

-- Partition function for automatic routing
CREATE OR REPLACE FUNCTION products_insert_trigger()
RETURNS TRIGGER AS $$
BEGIN
    CASE hashtext(NEW.user_id::text) % 4
        WHEN 0 THEN INSERT INTO products_shard_0 VALUES (NEW.*);
        WHEN 1 THEN INSERT INTO products_shard_1 VALUES (NEW.*);
        WHEN 2 THEN INSERT INTO products_shard_2 VALUES (NEW.*);
        WHEN 3 THEN INSERT INTO products_shard_3 VALUES (NEW.*);
    END CASE;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER products_insert_trigger
    BEFORE INSERT ON products
    FOR EACH ROW EXECUTE FUNCTION products_insert_trigger();
```

#### Connection Pooling and Read Replicas
```python
import asyncpg
from typing import List

class DatabaseManager:
    def __init__(self, primary_dsn: str, replica_dsns: List[str]):
        self.primary_pool = None
        self.replica_pools = []
        self.primary_dsn = primary_dsn
        self.replica_dsns = replica_dsns
        self.current_replica = 0
    
    async def initialize_pools(self):
        """Initialize connection pools"""
        # Primary database pool (writes)
        self.primary_pool = await asyncpg.create_pool(
            self.primary_dsn,
            min_size=10,
            max_size=50,
            command_timeout=60
        )
        
        # Read replica pools
        for replica_dsn in self.replica_dsns:
            pool = await asyncpg.create_pool(
                replica_dsn,
                min_size=5,
                max_size=25,
                command_timeout=60
            )
            self.replica_pools.append(pool)
    
    async def execute_write(self, query: str, *args):
        """Execute write operation on primary"""
        async with self.primary_pool.acquire() as conn:
            return await conn.execute(query, *args)
    
    async def fetch_read(self, query: str, *args):
        """Execute read operation on replica with load balancing"""
        if not self.replica_pools:
            # Fallback to primary if no replicas
            async with self.primary_pool.acquire() as conn:
                return await conn.fetch(query, *args)
        
        # Round-robin load balancing
        replica_pool = self.replica_pools[self.current_replica]
        self.current_replica = (self.current_replica + 1) % len(self.replica_pools)
        
        async with replica_pool.acquire() as conn:
            return await conn.fetch(query, *args)
```

---

## Conclusion

This comprehensive design document provides the technical foundation for building BorderPass AI, a scalable and secure AI-powered compliance automation system. The architecture emphasizes:

- **Microservices-based design** for independent scaling and deployment
- **Multi-modal ML models** achieving 95%+ accuracy in HS code classification
- **Robust security measures** including encryption, PII protection, and GDPR compliance
- **Horizontal scalability** supporting 1M+ products and 10,000+ daily classifications
- **Cloud-native deployment** on AWS with automated CI/CD pipelines
- **Comprehensive monitoring** and observability for production operations

The system is designed to handle the complex requirements of cross-border e-commerce while maintaining high performance, security, and regulatory compliance standards.

---

**Document Version**: 1.0  
**Last Updated**: February 2, 2026  
**Next Review**: March 2, 2026  
**Approved By**: BorderPass AI Engineering Team