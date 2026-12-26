# سوقي في جيبي (Souqi Fi Jeebi)

منصة إعلانات مبوّبة وتجارة مصمّمة للسوق السوداني، تدعم العربية (`RTL`) والعملة المحلية (`SDG`)، وتعتمد على معمارية `Wallet-First` ومعاملات ذرية في PostgreSQL لضمان النزاهة المالية ومنع التكرار.

## أبرز الخصائص
- **تجربة سوق مبوّب:** أقسام السيارات، العقارات، الإلكترونيات، المتاجر الموثّقة، إضافة/تعديل الإعلانات، الرفع (`Bump`)، والتمييز (`Featured`).
- **المحفظة والإيصالات:** شحن الرصيد عبر الإيصالات المحلية بدورة `pending_review`، واعتماد أو رفض نهائي مع سبب واضح.
- **الحوكمة والأمان:** فصل صلاحيات `RBAC`، مفاتيح `Idempotency-Key` للعمليات الحساسة، وسجل تدقيق غير قابل للتعديل (`audit_logs`).
- **الضبط على مستوى قاعدة البيانات:** قيود و`Triggers` لمنع تغيير حالة الإيصالات بعد الاعتماد أو الرفض.

## بنية المستودع
- `apps/mobile`: تطبيق الموبايل (Flutter / React Native).
- `apps/admin`: لوحة الإدارة ومراجعة الإيصالات والتدقيق.
- `services/api`: الواجهة الخلفية (Node.js / TypeScript) وربط المعاملات الذرية (`approveReceiptTx`, `rejectReceiptTx`, `purchasePackageTx`).
- `infra/db`: سكربتات SQL و`Triggers`.
- `assets/brand`: شعار وهوية **سوقي في جيبي**.
- `.github/workflows`: فحوصات CI التلقائية.

## التشغيل المحلي
```bash
cp .env.example .env
cd services/api
npm install
npm run typecheck
npm run build
