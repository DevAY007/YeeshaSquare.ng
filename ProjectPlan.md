---

# 📑 2. Project Plan (ProjectPlan.md or Word Doc)

This is *different from README. It’s more of a **blueprint + management doc*.  

👉 Suggested Structure:

### *1. Project Overview*
- Purpose: To build a digital Nigerian market square for vendors & customers.  
- Vision: Give online vendors (like Yeesha) a hub that feels like a real marketplace.  
- Goal: Ease product discovery, sales, and customer reach.  

### *2. System Architecture*
- MVC with Detailed + Onion + Repository  
- Separation of concerns (Frontend, API, Core, Infra)  
- Flow diagrams (User → Controller → Service → Repo → DB)  

### *3. Modules*
- *Vendor Module*: Register, kiosk setup, add products.  
- *Customer Module*: Register, search, upload item, buy.  
- *Cart & Checkout Module*: Add to cart, checkout, payment.  
- *Payment Module*: Wallet, Paystack, crypto.  
- *Admin Module*: Approve vendors, manage orders, disputes.  

### *4. API Endpoints*
List of planned endpoints:  
- POST /api/vendors/register  
- POST /api/customers/register  
- GET /api/products/{category}  
- POST /api/cart/add  
- POST /api/orders/create  
- POST /api/payments/checkout  

### *5. Database Design*
- Tables: Users, Vendors, Products, Orders, Cart, Payments, Kiosks  
- ER Diagram (to be drawn in LucidChart/DBDiagram)  

### *6. Milestones & Timeline*
| Milestone | Tasks | Timeline |
|-----------|-------|----------|
| Phase 1 | Setup repo, init MVC, DB config | Week 1 |
| Phase 2 | Vendor + Customer auth | Week 2 |
| Phase 3 | Product listing + kiosks | Week 3 |
| Phase 4 | Cart + Orders | Week 4 |
| Phase 5 | Payments | Week 5 |
| Phase 6 | Admin dashboard | Week 6 |
| Phase 7 | Deployment | Week 7 |

### *7. Risks & Mitigation*
- Risk: Payment failure → Mitigation: Add Wallet fallback.  
- Risk: Vendor spam → Mitigation: Admin approval flow.  
- Risk: Scalability → Mitigation: Use CQRS + caching (Redis).  

### *8. References*
- Inspired by Nigerian open markets.  
- References: UberEats, DoorDash, Kwik Delivery, Sendbox, Jumia.  

---