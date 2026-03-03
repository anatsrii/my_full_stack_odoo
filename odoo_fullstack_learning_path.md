# 🚀 Fullstack Odoo Developer — Learning Path ฉบับสมบูรณ์

> **เป้าหมาย:** สร้าง Custom Module ได้ตั้งแต่ Backend → Frontend → API Integration  
> **ระยะเวลา:** ~16 สัปดาห์ (4 เดือน)  
> **Stack หลัก:** Python · PostgreSQL · XML · JavaScript (OWL) · QWeb · JSON-RPC

---

## 📊 ภาพรวม Roadmap

```
Phase 0 (สัปดาห์ 1–2)    → Environment + Odoo Architecture
Phase 1 (สัปดาห์ 3–4)    → Core Apps (User Perspective)
Phase 2 (สัปดาห์ 5–7)    → Backend Development (Python + ORM)
Phase 3 (สัปดาห์ 8–9)    → Views & UI (XML + QWeb)
Phase 4 (สัปดาห์ 10–11)  → Frontend (JavaScript OWL Framework)
Phase 5 (สัปดาห์ 12–13)  → Advanced Features
Phase 6 (สัปดาห์ 14–15)  → Integration & API
Phase 7 (สัปดาห์ 16)     → Capstone Project
```

---

## 🛠️ Phase 0: Environment & Architecture (สัปดาห์ 1–2)

### 0.1 Dev Environment Setup

| เครื่องมือ | วัตถุประสงค์ |
|---|---|
| Ubuntu 22.04 / WSL2 | OS หลักสำหรับ dev |
| Python 3.10+ | Odoo รัน Python |
| PostgreSQL 14+ | ฐานข้อมูล |
| Git | Version control |
| VS Code + Python Extension | IDE |
| Odoo 17 Community | Source จาก GitHub |

```bash
# Clone Odoo source
git clone https://github.com/odoo/odoo.git --branch 17.0 --depth=1
cd odoo
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# รัน Odoo
python odoo-bin -d myodoo -r postgres --addons-path=addons --dev=all

# Scaffold module แรก
python odoo-bin scaffold my_first_module ../custom-addons/
```

### 0.2 Layer Architecture ของ Odoo

```
┌──────────────────────────────────────┐
│   Browser  (JavaScript / OWL)        │  ← Frontend Layer
├──────────────────────────────────────┤
│   QWeb Templates  (HTML/XML)         │  ← Template Engine
├──────────────────────────────────────┤
│   Controllers  (Python HTTP)         │  ← Web/API Layer
├──────────────────────────────────────┤
│   Models  (Python ORM)               │  ← Business Logic
├──────────────────────────────────────┤
│   PostgreSQL  Database               │  ← Data Layer
└──────────────────────────────────────┘
```

### 0.3 Module Structure ที่ต้องจำ

```
my_module/
├── __manifest__.py        # ชื่อ, version, dependencies, assets
├── __init__.py
├── models/                # Python: ORM + Business Logic
├── views/                 # XML: UI definitions
├── security/              # CSV + XML: Access control
├── data/                  # XML/CSV: Initial / demo data
├── wizard/                # Transient models (popup forms)
├── report/                # QWeb PDF reports
└── static/src/
    ├── js/                # OWL Components
    ├── xml/               # OWL Templates
    └── css/               # Stylesheets
```

### ✅ Checklist Phase 0

- [ ] Odoo รันได้บนเครื่อง local
- [ ] สร้าง Module skeleton ด้วย scaffold ได้
- [ ] อธิบาย Layer Architecture ได้
- [ ] เปิด `?debug=1` แล้วดู Technical Menu ได้
- [ ] รัน Odoo Shell และ query record แรกได้

---

## 📚 Phase 1: Core Apps — User + Developer Perspective (สัปดาห์ 3–4)

> เรียนรู้ทุก App ในฐานะ **ผู้ใช้ก่อน** แล้วค่อยมองผ่านสายตา **Developer** — เข้าใจ flow ธุรกิจก่อน จึงจะเขียน custom module ได้ถูกจุด

### Developer Mindset ขณะเรียน Apps

ขณะใช้งานแต่ละ App ให้เปิด `?debug=1` ใน URL และ Odoo Shell คู่กันเสมอ แล้วถามตัวเองว่า "ข้อมูลนี้เก็บใน Table ไหน? Method ไหนถูกเรียก?"

| ทำใน UI | คิดแบบ Dev |
|---|---|
| สร้าง Lead ใน CRM | `crm.lead` model → `create()` |
| แปลง Lead → Sales Order | `action_convert_to_opportunity()` → `sale.order` |
| ยืนยัน Sales Order | `action_confirm()` → state='sale' |
| รับสินค้าเข้าคลัง | `stock.picking.button_validate()` |
| สร้าง Invoice จาก SO | `_create_invoices()` → `account.move` |
| ชำระเงิน Invoice | `action_register_payment()` → `account.payment` |

```bash
# Odoo Shell — ทดสอบ ORM คู่กับการใช้ UI
python odoo-bin shell -d myodoo

env['sale.order'].search([('state','=','sale')], limit=5)
env['account.move'].browse(1).read(['name','state','amount_total'])
```

---

### 1.1 Sales & CRM (Day 1–2)

**Apps:** CRM, Sales  
**Models หลัก:** `crm.lead`, `sale.order`, `sale.order.line`

**เรียนรู้:**
- สร้าง Lead/Opportunity
- แปลง Lead → Quotation → Sales Order
- จัดการ Pipeline
- ติดตามลูกค้า

**ลองทำ:**
1. สร้างลูกค้า 3 ราย
2. สร้าง Lead 5 รายการ
3. ย้ายสถานะใน Pipeline
4. แปลงเป็น Quotation

**Developer Notes:**
```python
# Lead → Quotation — Odoo Shell
lead = env['crm.lead'].browse(1)
lead.action_new_quotation()          # สร้าง SO จาก lead

# ดู quotations ที่ผูกกับ lead นี้
env['sale.order'].search([('opportunity_id','=', lead.id)])
```

---

### 1.2 Inventory — คลังสินค้า (Day 3–4)

**App:** Inventory  
**Models หลัก:** `stock.picking`, `stock.move`, `stock.move.line`, `stock.quant`

**เรียนรู้:**
- สร้าง Product
- รับสินค้าเข้า (Receipt)
- ส่งสินค้าออก (Delivery)
- ตรวจนับสต็อก (Inventory Adjustment)
- ย้ายสินค้าระหว่างคลัง (Internal Transfer)

**ลองทำ:**
1. สร้างสินค้า 5 รายการ
2. รับสินค้าเข้าคลัง
3. สร้าง Sales Order และส่งสินค้า
4. ตรวจสอบสต็อกคงเหลือ

**Developer Notes:**
```python
# ดูสต็อกคงเหลือของสินค้า
product = env['product.product'].browse(1)
quants = env['stock.quant'].search([
    ('product_id','=', product.id),
    ('location_id.usage','=','internal'),
])
for q in quants:
    print(q.location_id.name, q.quantity)

# ดู picking ทั้งหมดที่ยังค้างอยู่
env['stock.picking'].search([('state','in',['confirmed','assigned'])])
```

---

### 1.3 Purchase — จัดซื้อ (Day 5)

**App:** Purchase  
**Models หลัก:** `purchase.order`, `purchase.order.line`

**เรียนรู้:**
- สร้าง Purchase Order (PO)
- รับสินค้าจาก Supplier
- จัดการ Supplier
- Reordering Rules (สั่งซื้ออัตโนมัติ)

**ลองทำ:**
1. สร้าง Supplier 2 ราย
2. สร้าง PO และยืนยัน
3. รับสินค้าเข้าคลัง
4. สร้าง Reordering Rule

**Developer Notes:**
```python
# PO flow: draft → purchase → done
po = env['purchase.order'].browse(1)
print(po.state)           # draft / purchase / done
print(po.picking_ids)     # stock.picking ที่ถูกสร้าง
```

---

### 1.4 Invoicing & Accounting (Week 2: Day 1–3)

**Apps:** Invoicing, Accounting  
**Models หลัก:** `account.move`, `account.move.line`, `account.payment`

**เรียนรู้:**
- สร้าง Invoice จาก Sales Order
- บันทึกการชำระเงิน
- ดูรายงานการเงิน
- Chart of Accounts

**ลองทำ:**
1. สร้าง Invoice จาก SO
2. บันทึกรับเงิน
3. ดูรายงานยอดขาย

**Developer Notes:**
```python
# account.move types
# out_invoice  = Customer Invoice
# in_invoice   = Vendor Bill
# out_refund   = Customer Credit Note
# in_refund    = Vendor Credit Note

invoices = env['account.move'].search([
    ('move_type','=','out_invoice'),
    ('state','=','posted'),
])
print(invoices.mapped('amount_total'))
```

---

### 1.5 Point of Sale (Week 2: Day 4–5)

**App:** Point of Sale  
**Models หลัก:** `pos.session`, `pos.order`, `pos.order.line`

**เรียนรู้:**
- ตั้งค่า POS Session
- ขายสินค้าผ่านหน้าร้าน
- จัดการเงินสด
- สินค้าบาร์โค้ด

**ลองทำ:**
1. เปิด POS Session
2. ขายสินค้า 3 รายการ
3. ปิด Session และนับเงิน

---

### 1.6 Project (Week 3: Day 1–3)

**App:** Project  
**Models หลัก:** `project.project`, `project.task`, `account.analytic.line`

**เรียนรู้:**
- สร้าง Project
- สร้าง Task
- จัดการ Timeline
- Timesheet

**ลองทำ:**
1. สร้าง Project "Website Redesign"
2. สร้าง Task 5 งาน
3. บันทึกเวลาทำงาน (Timesheet)

**Developer Notes:**
```python
# ดู timesheet ทั้งหมดของ project
project = env['project.project'].browse(1)
timesheets = env['account.analytic.line'].search([
    ('project_id','=', project.id)
])
total_hours = sum(timesheets.mapped('unit_amount'))
print(f"Total hours: {total_hours}")
```

---

### 1.7 Manufacturing — MRP (Week 3: Day 4–5)

**App:** Manufacturing  
**Models หลัก:** `mrp.production`, `mrp.bom`, `mrp.bom.line`

**เรียนรู้:**
- Bill of Materials (BOM)
- Manufacturing Order
- Work Centers
- Routing

**ลองทำ:**
1. สร้าง BOM สำหรับสินค้าประกอบ
2. สร้าง MO และผลิต
3. ตรวจสอบวัตถุดิบที่ใช้

**Developer Notes:**
```python
# Manufacturing Order states: draft → confirmed → progress → done
mo = env['mrp.production'].browse(1)
print(mo.state)
print(mo.move_raw_ids)       # วัตถุดิบที่ต้องใช้
print(mo.move_finished_ids)  # สินค้าที่ผลิตออกมา
```

---

### 1.8 Website & eCommerce (Week 4)

**Apps:** Website, eCommerce  
**Models หลัก:** `website`, `product.template`, `sale.order` (website flow)

**เรียนรู้:**
- สร้าง Website ด้วย Drag & Drop
- สร้าง Page, ตั้งค่า Theme, SEO
- สร้าง Product สำหรับขายออนไลน์
- ตั้งค่า Payment & Shipping

**ลองทำ:**
1. สร้าง Homepage + Page "About Us"
2. สร้างสินค้า 3 รายการสำหรับ eCommerce
3. ทดสอบสั่งซื้อแบบ end-to-end

---

### 1.9 HR & Time Off (Week 5)

**Apps:** Employees, Time Off  
**Models หลัก:** `hr.employee`, `hr.department`, `hr.leave`, `hr.leave.allocation`

**เรียนรู้:**
- สร้าง Employee Profile
- จัดการ Department
- ขอลางาน / อนุมัติลางาน

**ลองทำ:**
1. สร้าง Department 3 แผนก
2. สร้าง Employee 5 คน
3. สร้าง Leave Type "ลาพักร้อน"
4. ขอลา 3 วัน และอนุมัติคำขอ

---

### Workflow ที่ต้องลองเชื่อมครบวงจร

```
Workflow 1: ขายของ (ที่ใช้บ่อยที่สุด)
CRM Lead → Quotation → Sales Order → Delivery Order → Invoice → Payment

Workflow 2: ผลิตสินค้า
Sales Order → Manufacturing Order → Consume Materials → Produce → Deliver

Workflow 3: ซื้อมาขาย
Purchase Order → Receipt (เข้าคลัง) → Sales Order → Delivery → Invoice

Workflow 4: โปรเจกต์บริการ
Sales Order → Project → Tasks → Timesheet → Invoice (based on timesheet)
```

### เกณฑ์สำเร็จ Phase 1

- [ ] ทำ Workflow 1–4 ครบทุก workflow จนถึง payment
- [ ] บอกได้ว่าแต่ละ step เรียก model/method อะไร
- [ ] ดู table structure ใน PostgreSQL ได้
- [ ] อ่าน source code ของ module `sale` พอเข้าใจ
- [ ] ใช้ CRM สร้าง Lead และแปลงเป็น Sales ได้
- [ ] จัดการ Inventory รับ-ส่งสินค้าได้
- [ ] สร้าง Invoice และบันทึกการชำระเงินได้
- [ ] สร้าง Website และ eCommerce ได้
- [ ] สร้าง Project และบันทึก Timesheet ได้
- [ ] อธิบายได้ว่าแอพไหนเชื่อมกันยังไง

---

## 🐍 Phase 2: Backend Development — Python + ORM (สัปดาห์ 5–7)

### 2.1 Model และ Fields ทุกประเภท

```python
# models/estate_property.py
from odoo import models, fields, api
from odoo.exceptions import UserError, ValidationError

class EstateProperty(models.Model):
    _name        = 'estate.property'
    _description = 'Real Estate Property'
    _order       = 'id desc'
    _rec_name    = 'name'

    # Basic Fields
    name              = fields.Char(string='Name', required=True, copy=False)
    description       = fields.Text()
    postcode          = fields.Char()
    active            = fields.Boolean(default=True)
    expected_price    = fields.Float(required=True, digits=(12, 2))
    selling_price     = fields.Float(readonly=True, copy=False)
    bedrooms          = fields.Integer(default=2)
    date_availability = fields.Date(default=lambda self: fields.Date.today())

    # Selection Field
    state = fields.Selection([
        ('new',           'New'),
        ('offer_received','Offer Received'),
        ('offer_accepted','Offer Accepted'),
        ('sold',          'Sold'),
        ('cancelled',     'Cancelled'),
    ], default='new', required=True, copy=False, tracking=True)

    garden_orientation = fields.Selection([
        ('north','North'), ('south','South'),
        ('east','East'),   ('west','West'),
    ])

    # Relational Fields
    property_type_id = fields.Many2one('estate.property.type', string='Type')
    user_id   = fields.Many2one('res.users', default=lambda self: self.env.user)
    partner_id = fields.Many2one('res.partner', string='Buyer', copy=False)
    tag_ids   = fields.Many2many('estate.property.tag', string='Tags')
    offer_ids = fields.One2many('estate.property.offer', 'property_id')

    # Computed Fields
    living_area = fields.Integer()
    garden_area = fields.Integer()
    garden      = fields.Boolean()
    total_area  = fields.Integer(compute='_compute_total_area', store=True)
    best_price  = fields.Float(compute='_compute_best_price')

    @api.depends('living_area', 'garden_area')
    def _compute_total_area(self):
        for prop in self:
            prop.total_area = prop.living_area + prop.garden_area

    @api.depends('offer_ids.price')
    def _compute_best_price(self):
        for prop in self:
            prop.best_price = max(prop.offer_ids.mapped('price'), default=0.0)
```

### 2.2 API Decorators ทั้งหมด

```python
    @api.onchange('garden')
    def _onchange_garden(self):
        if self.garden:
            self.garden_area = 10
            self.garden_orientation = 'north'
        else:
            self.garden_area = 0
            self.garden_orientation = False

    @api.constrains('expected_price', 'selling_price')
    def _check_selling_price(self):
        for prop in self:
            if prop.selling_price > 0:
                if prop.selling_price < prop.expected_price * 0.9:
                    raise ValidationError(
                        "Selling price ต้องไม่ต่ำกว่า 90% ของ expected price!")

    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            vals.setdefault('state', 'new')
        return super().create(vals_list)

    def write(self, vals):
        if 'state' in vals and vals['state'] == 'sold':
            if any(p.state == 'cancelled' for p in self):
                raise UserError("Cancelled property ไม่สามารถ mark เป็น sold ได้!")
        return super().write(vals)

    def action_sold(self):
        for prop in self:
            if prop.state == 'cancelled':
                raise UserError("Cancelled property ไม่สามารถขายได้!")
            prop.state = 'sold'
        return True

    def action_cancel(self):
        for prop in self:
            if prop.state == 'sold':
                raise UserError("Sold property ไม่สามารถ cancel ได้!")
            prop.state = 'cancelled'
        return True
```

### 2.3 ORM Methods ที่ใช้บ่อย

```python
# CRUD
record = env['estate.property'].create({'name': 'Baan Sukhumvit', 'expected_price': 5000000.0})
record.write({'state': 'offer_received', 'bedrooms': 3})
record.unlink()
env['estate.property'].browse([1, 2, 3])

# Search — Domain Syntax
# operators: =, !=, >, >=, <, <=, like, ilike, in, not in, child_of
props = env['estate.property'].search([
    ('state', 'in', ['new', 'offer_received']),
    ('expected_price', '>=', 1000000),
    ('property_type_id.name', 'ilike', 'condo'),
], order='expected_price desc', limit=10)

count = env['estate.property'].search_count([('state', '=', 'new')])

data = env['estate.property'].search_read(
    domain=[('active', '=', True)],
    fields=['name', 'expected_price', 'state'],
    limit=20,
)

# Recordset Operations
prices    = props.mapped('expected_price')          # list[float]
types     = props.mapped('property_type_id')        # recordset
sold      = props.filtered(lambda p: p.state == 'sold')
sorted_p  = props.sorted('expected_price', reverse=True)

# sudo() — bypass access rights
env['estate.property'].sudo().search([])

# with_context()
env['estate.property'].with_context(lang='th_TH').search([])
```

### 2.4 Inheritance — 3 รูปแบบ

```python
# 1. Classical — ต่อ model เดิม ไม่สร้าง table ใหม่
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    custom_note = fields.Text(string='Internal Note')

    def action_confirm(self):
        result = super().action_confirm()
        for order in self:
            order.custom_note = f"Confirmed at {fields.Datetime.now()}"
        return result


# 2. Prototype — copy fields สร้าง table ใหม่
class HospitalPatient(models.Model):
    _name    = 'hospital.patient'
    _inherit = 'res.partner'
    _description = 'Hospital Patient'

    blood_type = fields.Selection([
        ('a','A'), ('b','B'), ('o','O'), ('ab','AB')
    ])


# 3. Delegation — ใช้ _inherits (proxy many2one)
class HotelRoom(models.Model):
    _name     = 'hotel.room'
    _inherits = {'product.product': 'product_id'}
    _description = 'Hotel Room'

    product_id = fields.Many2one('product.product', required=True, ondelete='cascade')
    floor      = fields.Integer()
    room_type  = fields.Selection([
        ('single','Single'), ('double','Double'), ('suite','Suite')
    ])
```

### 2.5 Wizard (TransientModel)

```python
# wizard/offer_discount_wizard.py
from odoo import models, fields

class OfferDiscountWizard(models.TransientModel):
    _name        = 'estate.offer.discount.wizard'
    _description = 'Apply Discount Wizard'

    property_ids = fields.Many2many('estate.property', string='Properties')
    discount_pct = fields.Float(string='Discount (%)', default=5.0)
    reason       = fields.Text(string='Reason')

    def action_apply(self):
        for prop in self.property_ids:
            new_price = prop.expected_price * (1 - self.discount_pct / 100)
            prop.write({'expected_price': new_price})
        return {'type': 'ir.actions.act_window_close'}
```

### ✅ Checklist Phase 2

- [ ] สร้าง Model พร้อม Fields ครบทุกประเภทได้
- [ ] เขียน Domain search ได้
- [ ] ใช้ `@api.depends`, `@api.onchange`, `@api.constrains` ได้
- [ ] Override `create()` และ `write()` ได้
- [ ] Inherit model 3 แบบได้
- [ ] สร้าง Wizard ได้
- [ ] **Project:** สร้าง module `estate` ตาม Odoo Official Tutorial จนครบ

---

## 🖥️ Phase 3: Views & UI (สัปดาห์ 8–9)

### 3.1 Form View

```xml
<record id="view_estate_property_form" model="ir.ui.view">
    <field name="name">estate.property.form</field>
    <field name="model">estate.property</field>
    <field name="arch" type="xml">
        <form string="Property">
            <header>
                <button name="action_sold" string="Mark as Sold"
                        type="object" class="btn-primary"
                        attrs="{'invisible': [('state','in',['sold','cancelled'])]}"/>
                <button name="action_cancel" string="Cancel" type="object"
                        attrs="{'invisible': [('state','in',['sold','cancelled'])]}"/>
                <field name="state" widget="statusbar"
                       statusbar_visible="new,offer_received,offer_accepted,sold"/>
            </header>
            <sheet>
                <!-- Smart Buttons -->
                <div class="oe_button_box" name="button_box">
                    <button class="oe_stat_button" type="object"
                            name="action_view_offers" icon="fa-handshake-o">
                        <field string="Offers" name="offer_count" widget="statinfo"/>
                    </button>
                </div>

                <div class="oe_title">
                    <h1><field name="name" placeholder="Property Name..."/></h1>
                    <field name="tag_ids" widget="many2many_tags"
                           options="{'color_field': 'color'}"/>
                </div>

                <group>
                    <group string="Property Details">
                        <field name="property_type_id"/>
                        <field name="postcode"/>
                        <field name="date_availability"/>
                    </group>
                    <group string="Pricing">
                        <field name="expected_price"/>
                        <field name="best_price"/>
                        <field name="selling_price"/>
                    </group>
                </group>

                <notebook>
                    <page string="Description">
                        <group>
                            <field name="bedrooms"/>
                            <field name="living_area"/>
                            <field name="garden"/>
                            <field name="garden_area"
                                   attrs="{'invisible': [('garden','=',False)],
                                           'required':  [('garden','=',True)]}"/>
                            <field name="garden_orientation"
                                   attrs="{'invisible': [('garden','=',False)]}"/>
                            <field name="total_area"/>
                        </group>
                    </page>
                    <page string="Offers">
                        <field name="offer_ids">
                            <tree editable="bottom"
                                  decoration-success="status=='accepted'"
                                  decoration-danger="status=='refused'">
                                <field name="price"/>
                                <field name="partner_id"/>
                                <field name="validity"/>
                                <field name="date_deadline"/>
                                <field name="status" invisible="1"/>
                                <button name="action_accept" string="✔" type="object"/>
                                <button name="action_refuse" string="✘" type="object"/>
                            </tree>
                        </field>
                    </page>
                    <page string="Other Info">
                        <group>
                            <field name="user_id"/>
                            <field name="partner_id"/>
                        </group>
                    </page>
                </notebook>
            </sheet>
            <div class="oe_chatter">
                <field name="message_follower_ids"/>
                <field name="activity_ids"/>
                <field name="message_ids"/>
            </div>
        </form>
    </field>
</record>
```

### 3.2 List View

```xml
<record id="view_estate_property_list" model="ir.ui.view">
    <field name="name">estate.property.list</field>
    <field name="model">estate.property</field>
    <field name="arch" type="xml">
        <tree string="Properties"
              decoration-success="state == 'offer_accepted'"
              decoration-bf="state == 'offer_accepted'"
              decoration-muted="state in ('sold','cancelled')">
            <field name="name"/>
            <field name="property_type_id"/>
            <field name="postcode"/>
            <field name="bedrooms"/>
            <field name="living_area"/>
            <field name="expected_price"/>
            <field name="best_price"/>
            <field name="selling_price"/>
            <field name="date_availability" optional="hide"/>
            <field name="user_id"           optional="hide"/>
            <field name="state" invisible="1"/>
        </tree>
    </field>
</record>
```

### 3.3 Search View

```xml
<record id="view_estate_property_search" model="ir.ui.view">
    <field name="name">estate.property.search</field>
    <field name="model">estate.property</field>
    <field name="arch" type="xml">
        <search>
            <field name="name"/>
            <field name="postcode"/>
            <field name="property_type_id"/>
            <filter string="Available" name="available"
                    domain="[('state','in',['new','offer_received'])]"/>
            <filter string="My Properties" name="mine"
                    domain="[('user_id','=',uid)]"/>
            <separator/>
            <filter string="Has Garden" name="has_garden"
                    domain="[('garden','=',True)]"/>
            <group expand="0" string="Group By">
                <filter string="Type"       name="by_type"
                        context="{'group_by': 'property_type_id'}"/>
                <filter string="Postcode"   name="by_postcode"
                        context="{'group_by': 'postcode'}"/>
                <filter string="Salesperson" name="by_user"
                        context="{'group_by': 'user_id'}"/>
            </group>
        </search>
    </field>
</record>
```

### 3.4 Kanban View

```xml
<record id="view_estate_property_kanban" model="ir.ui.view">
    <field name="name">estate.property.kanban</field>
    <field name="model">estate.property</field>
    <field name="arch" type="xml">
        <kanban default_group_by="property_type_id" quick_create="false">
            <field name="name"/>
            <field name="expected_price"/>
            <field name="best_price"/>
            <field name="state"/>
            <templates>
                <t t-name="kanban-box">
                    <div class="oe_kanban_card oe_kanban_global_click">
                        <div class="oe_kanban_content">
                            <div class="o_kanban_record_top">
                                <strong><field name="name"/></strong>
                            </div>
                            <div class="o_kanban_record_body">
                                <div>Expected: <field name="expected_price"/> ฿</div>
                                <div t-if="record.best_price.value">
                                    Best: <field name="best_price"/> ฿
                                </div>
                            </div>
                            <div class="o_kanban_record_bottom">
                                <div class="oe_kanban_bottom_right">
                                    <field name="user_id" widget="many2one_avatar_user"/>
                                </div>
                            </div>
                        </div>
                    </div>
                </t>
            </templates>
        </kanban>
    </field>
</record>
```

### 3.5 Action & Menu

```xml
<record id="action_estate_property" model="ir.actions.act_window">
    <field name="name">Properties</field>
    <field name="res_model">estate.property</field>
    <field name="view_mode">list,form,kanban</field>
    <field name="context">{'search_default_available': 1}</field>
</record>

<menuitem id="menu_estate_root"      name="Real Estate" sequence="10"/>
<menuitem id="menu_estate_properties" name="Properties"
          parent="menu_estate_root" action="action_estate_property"/>
<menuitem id="menu_estate_settings"  name="Settings"
          parent="menu_estate_root" sequence="99"/>
```

### 3.6 QWeb PDF Report

```xml
<template id="report_property_summary">
    <t t-call="web.html_container">
        <t t-call="web.external_layout">
            <div class="page">
                <h2>Property Summary Report</h2>
                <table class="table table-bordered">
                    <thead>
                        <tr>
                            <th>Name</th><th>Type</th>
                            <th>Expected Price</th><th>Status</th>
                        </tr>
                    </thead>
                    <tbody>
                        <t t-foreach="docs" t-as="prop">
                            <tr>
                                <td><t t-esc="prop.name"/></td>
                                <td><t t-esc="prop.property_type_id.name"/></td>
                                <td><t t-esc="prop.expected_price"/></td>
                                <td><t t-esc="prop.state"/></td>
                            </tr>
                        </t>
                    </tbody>
                </table>
            </div>
        </t>
    </t>
</template>

<record id="action_report_property" model="ir.actions.report">
    <field name="name">Property Summary</field>
    <field name="model">estate.property</field>
    <field name="report_type">qweb-pdf</field>
    <field name="report_name">estate.report_property_summary</field>
    <field name="binding_model_id" ref="model_estate_property"/>
    <field name="binding_type">report</field>
</record>
```

### ✅ Checklist Phase 3

- [ ] สร้าง Form/List/Kanban/Search view ครบได้
- [ ] ใช้ `attrs` สำหรับ invisible/required/readonly conditions ได้
- [ ] ใช้ `decoration-*` ใน list view ได้
- [ ] สร้าง Smart Buttons ได้
- [ ] เพิ่ม Chatter ใน form ได้
- [ ] สร้าง QWeb PDF Report ได้
- [ ] Inherit และ extend view ของ module อื่นได้

---

## ⚡ Phase 4: Frontend — JavaScript & OWL Framework (สัปดาห์ 10–11)

### 4.1 OWL Component พื้นฐาน

```javascript
/** @odoo-module **/
// static/src/js/property_dashboard.js

import { Component, useState, onWillStart } from "@odoo/owl";
import { registry }   from "@web/core/registry";
import { useService } from "@web/core/utils/hooks";

class PropertyDashboard extends Component {
    static template = "estate.PropertyDashboard";
    static props    = {};

    setup() {
        this.state = useState({
            properties: [],
            totalValue: 0,
            loading:    true,
            filter:     'new',
        });

        this.orm          = useService("orm");
        this.notification = useService("notification");
        this.action       = useService("action");

        onWillStart(async () => {
            await this.loadData();
        });
    }

    async loadData() {
        this.state.loading = true;
        const props = await this.orm.searchRead(
            "estate.property",
            [["state", "=", this.state.filter]],
            ["name", "expected_price", "postcode", "property_type_id"],
            { limit: 50 }
        );
        this.state.properties = props;
        this.state.totalValue = props.reduce((s, p) => s + p.expected_price, 0);
        this.state.loading    = false;
    }

    async onFilterChange(f) {
        this.state.filter = f;
        await this.loadData();
    }

    openProperty(id) {
        this.action.doAction({
            type:      "ir.actions.act_window",
            res_model: "estate.property",
            res_id:    id,
            views:     [[false, "form"]],
            target:    "current",
        });
    }
}

registry.category("actions").add("estate.property_dashboard", PropertyDashboard);
```

```xml
<!-- static/src/xml/property_dashboard.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="estate.PropertyDashboard" owl="1">
        <div class="o_property_dashboard p-4">

            <div class="d-flex justify-content-between align-items-center mb-4">
                <h2 class="m-0">🏠 Property Dashboard</h2>
                <div class="btn-group">
                    <button class="btn btn-sm btn-outline-primary"
                            t-on-click="() => this.onFilterChange('new')">New</button>
                    <button class="btn btn-sm btn-outline-success"
                            t-on-click="() => this.onFilterChange('offer_accepted')">Accepted</button>
                    <button class="btn btn-sm btn-outline-secondary"
                            t-on-click="() => this.onFilterChange('sold')">Sold</button>
                </div>
            </div>

            <div class="alert alert-info mb-4">
                Total: <strong t-esc="state.properties.length"/> properties |
                Value: <strong t-esc="state.totalValue.toLocaleString()"/> ฿
            </div>

            <t t-if="state.loading">
                <div class="text-center py-5">
                    <i class="fa fa-spinner fa-spin fa-2x"/>
                    <p class="mt-2">Loading...</p>
                </div>
            </t>
            <t t-else="">
                <div class="row">
                    <t t-foreach="state.properties" t-as="prop" t-key="prop.id">
                        <div class="col-md-4 mb-3">
                            <div class="card h-100 shadow-sm" style="cursor:pointer"
                                 t-on-click="() => this.openProperty(prop.id)">
                                <div class="card-body">
                                    <h5 class="card-title"><t t-esc="prop.name"/></h5>
                                    <p class="text-muted mb-1">
                                        <i class="fa fa-map-marker me-1"/>
                                        <t t-esc="prop.postcode"/>
                                    </p>
                                    <p class="fw-bold text-success">
                                        ฿ <t t-esc="prop.expected_price.toLocaleString()"/>
                                    </p>
                                </div>
                            </div>
                        </div>
                    </t>
                </div>
            </t>
        </div>
    </t>
</templates>
```

### 4.2 Custom Field Widget

```javascript
/** @odoo-module **/
import { registry }           from "@web/core/registry";
import { standardFieldProps } from "@web/views/fields/standard_field_props";
import { Component }          from "@odoo/owl";

class StarWidget extends Component {
    static template = "estate.StarWidget";
    static props    = { ...standardFieldProps };

    get stars() {
        const value = this.props.record.data[this.props.name] || 0;
        return [1, 2, 3].map(i => ({ value: i, active: i <= value }));
    }

    setValue(v) {
        if (!this.props.readonly) {
            this.props.record.update({ [this.props.name]: v });
        }
    }
}

registry.category("fields").add("star_rating", {
    component:      StarWidget,
    supportedTypes: ["integer"],
});
```

### 4.3 Register Assets ใน __manifest__.py

```python
{
    'name': 'Real Estate',
    'version': '17.0.1.0.0',
    'depends': ['base', 'mail'],
    'assets': {
        'web.assets_backend': [
            'estate/static/src/js/property_dashboard.js',
            'estate/static/src/js/star_widget.js',
            'estate/static/src/xml/property_dashboard.xml',
            'estate/static/src/xml/star_widget.xml',
            'estate/static/src/css/estate.css',
        ],
    },
    'data': [
        'security/estate_security.xml',
        'security/ir.model.access.csv',
        'views/estate_property_views.xml',
        'views/menus.xml',
        'report/property_report.xml',
        'data/ir_cron_data.xml',
    ],
}
```

### ✅ Checklist Phase 4

- [ ] สร้าง OWL Component พร้อม `useState` และ `onWillStart` ได้
- [ ] ใช้ `useService('orm')`, `useService('action')`, `useService('notification')` ได้
- [ ] เปิด form view จาก JavaScript ได้
- [ ] สร้าง Custom Field Widget ได้
- [ ] Register Client Action ได้
- [ ] เข้าใจ Asset Bundle และลำดับการโหลด JS/XML

---

## 🔧 Phase 5: Advanced Features (สัปดาห์ 12–13)

### 5.1 Mail Thread & Chatter

```python
class EstateProperty(models.Model):
    _name    = 'estate.property'
    _inherit = ['mail.thread', 'mail.activity.mixin']

    # tracking=True → log การเปลี่ยนแปลงลง chatter อัตโนมัติ
    state          = fields.Selection(..., tracking=True)
    expected_price = fields.Float(..., tracking=True)
    user_id        = fields.Many2one(..., tracking=True)

    def action_sold(self):
        self.write({'state': 'sold'})
        self.message_post(
            body     = "<b>Property has been sold! 🎉</b>",
            msg_type = 'notification',
        )
        self.activity_schedule(
            'mail.mail_activity_data_todo',
            summary = 'Create invoice for sold property',
            user_id = self.env.ref('base.user_admin').id,
        )
```

### 5.2 Scheduled Actions (Cron)

```python
    @api.model
    def _cron_expire_old_properties(self):
        expired = self.search([
            ('date_availability', '<', fields.Date.today()),
            ('state', '=', 'new'),
        ])
        if expired:
            expired.write({'state': 'cancelled'})
            for prop in expired:
                prop.message_post(body="Auto-cancelled: availability date passed.")
```

```xml
<!-- data/ir_cron_data.xml -->
<record id="ir_cron_expire_properties" model="ir.cron">
    <field name="name">Estate: Expire Old Properties</field>
    <field name="model_id" ref="model_estate_property"/>
    <field name="state">code</field>
    <field name="code">model._cron_expire_old_properties()</field>
    <field name="interval_number">1</field>
    <field name="interval_type">days</field>
    <field name="numbercall">-1</field>
    <field name="active">True</field>
</record>
```

### 5.3 Email Templates

```xml
<record id="email_template_offer_received" model="mail.template">
    <field name="name">Estate: Offer Received</field>
    <field name="model_id" ref="model_estate_property"/>
    <field name="email_to">{{ object.user_id.email }}</field>
    <field name="subject">New Offer on "{{ object.name }}"</field>
    <field name="body_html"><![CDATA[
        <p>Dear {{ object.user_id.name }},</p>
        <p>A new offer of <strong>฿{{ "{:,.2f}".format(object.best_price) }}</strong>
           has been received for <strong>{{ object.name }}</strong>.</p>
    ]]></field>
</record>
```

```python
    def action_notify_salesperson(self):
        template = self.env.ref('estate.email_template_offer_received')
        for prop in self:
            template.send_mail(prop.id, force_send=True)
```

### 5.4 Security — Groups & Record Rules

```xml
<!-- security/estate_security.xml -->
<record id="group_estate_user" model="res.groups">
    <field name="name">User</field>
    <field name="category_id" ref="base.module_category_services"/>
    <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
</record>

<record id="group_estate_manager" model="res.groups">
    <field name="name">Manager</field>
    <field name="category_id" ref="base.module_category_services"/>
    <field name="implied_ids" eval="[(4, ref('group_estate_user'))]"/>
</record>

<!-- User เห็นเฉพาะ property ของตัวเอง -->
<record id="rule_property_user" model="ir.rule">
    <field name="name">Estate Property: Personal</field>
    <field name="model_id" ref="model_estate_property"/>
    <field name="domain_force">[('user_id','=',user.id)]</field>
    <field name="groups" eval="[(4, ref('group_estate_user'))]"/>
</record>

<!-- Manager เห็นทุกอย่าง -->
<record id="rule_property_manager" model="ir.rule">
    <field name="name">Estate Property: All (Manager)</field>
    <field name="model_id" ref="model_estate_property"/>
    <field name="domain_force">[(1,'=',1)]</field>
    <field name="groups" eval="[(4, ref('group_estate_manager'))]"/>
</record>
```

```csv
# security/ir.model.access.csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_estate_property_user,estate.property user,model_estate_property,group_estate_user,1,1,1,0
access_estate_property_manager,estate.property manager,model_estate_property,group_estate_manager,1,1,1,1
```

### ✅ Checklist Phase 5

- [ ] เพิ่ม `mail.thread` + `mail.activity.mixin` และ tracking fields ได้
- [ ] ส่ง message ลง chatter จาก Python ได้
- [ ] สร้าง Cron Job ได้
- [ ] สร้าง Email Template และส่ง email ได้
- [ ] ตั้งค่า Security Groups + Record Rules ได้
- [ ] เข้าใจความต่างระหว่าง Access Rights กับ Record Rules

---

## 🌐 Phase 6: Integration & API (สัปดาห์ 14–15)

### 6.1 Custom HTTP Controller

```python
# controllers/main.py
from odoo import http
from odoo.http import request
import json

class EstateController(http.Controller):

    # JSON API สำหรับ mobile / external apps
    @http.route('/estate/api/properties', type='json',
                auth='user', methods=['POST'], csrf=False)
    def api_get_properties(self, state='new', limit=20, **kwargs):
        props = request.env['estate.property'].search_read(
            domain=[('state', '=', state)],
            fields=['name', 'expected_price', 'postcode', 'state'],
            limit=limit,
        )
        return {'status': 'ok', 'count': len(props), 'properties': props}

    # Webhook สำหรับรับ callback จาก LINE / Facebook
    @http.route('/estate/webhook', type='json',
                auth='public', methods=['POST'], csrf=False)
    def webhook_handler(self, **kwargs):
        data  = json.loads(request.httprequest.data)
        event = data.get('event')

        if event == 'new_inquiry':
            payload = data.get('payload', {})
            request.env['crm.lead'].sudo().create({
                'name':         payload.get('subject', 'Website Inquiry'),
                'partner_name': payload.get('name'),
                'email_from':   payload.get('email'),
                'description':  payload.get('message'),
            })
            return {'status': 'created'}
        return {'status': 'ignored'}

    # Website HTML page (public)
    @http.route('/properties', type='http', auth='public', website=True)
    def property_listing_page(self, **kwargs):
        properties = request.env['estate.property'].sudo().search([
            ('state', 'in', ['new', 'offer_received'])
        ])
        return request.render('estate.website_property_listing', {
            'properties': properties,
        })
```

### 6.2 เรียก Odoo API จาก External Script

```python
# external_client.py — เชื่อม The Assist กับ Odoo
import requests

class OdooClient:
    def __init__(self, url, db, username, password):
        self.url     = url
        self.uid     = None
        self._s      = requests.Session()
        resp         = self._rpc('res.users', 'authenticate',
                                 [db, username, password, {}])
        self.uid     = resp

    def _rpc(self, model, method, args, kwargs=None):
        payload = {
            "jsonrpc": "2.0", "method": "call",
            "params": {
                "model": model, "method": method,
                "args": args, "kwargs": kwargs or {}
            }
        }
        return self._s.post(
            f"{self.url}/web/dataset/call_kw", json=payload
        ).json().get('result')

    def search_read(self, model, domain, fields, limit=10):
        return self._rpc(model, 'search_read', [domain],
                         {'fields': fields, 'limit': limit,
                          'context': {'uid': self.uid}})

    def create(self, model, vals):
        return self._rpc(model, 'create', [vals],
                         {'context': {'uid': self.uid}})


# ตัวอย่างใช้งาน
odoo = OdooClient('http://localhost:8069', 'myodoo', 'admin', 'admin')

# ดึง properties
props = odoo.search_read('estate.property',
                         [['state', '=', 'new']],
                         ['name', 'expected_price'])
for p in props:
    print(f"{p['name']} — ฿{p['expected_price']:,.0f}")

# สร้าง CRM Lead จาก chatbot
lead_id = odoo.create('crm.lead', {
    'name':         'Interested in condo Sukhumvit',
    'partner_name': 'สมชาย ใจดี',
    'email_from':   'somchai@example.com',
})
print(f"Created lead ID: {lead_id}")
```

### ✅ Checklist Phase 6

- [ ] สร้าง JSON API Endpoint ได้
- [ ] สร้าง Webhook receiver สำหรับ LINE/Facebook ได้
- [ ] สร้าง Website HTML page ได้
- [ ] เรียก Odoo API จาก external Python script ได้
- [ ] **Bonus:** เชื่อม The Assist กับ Odoo ผ่าน API ได้จริง

---

## 🏆 Phase 7: Capstone Project (สัปดาห์ 16)

### Module: `theassist_crm` — AI Chatbot Management

```
theassist_crm/
├── __manifest__.py
├── models/
│   ├── chatbot_session.py         # บทสนทนา + computed analytics
│   ├── chatbot_intent.py          # Intent / category
│   └── res_partner_inherit.py     # เพิ่ม chatbot fields ใน Contact
├── views/
│   ├── chatbot_session_views.xml
│   └── menus.xml
├── wizard/
│   └── session_export_wizard.py
├── report/
│   └── session_summary_report.xml
├── controllers/
│   └── webhook.py                 # รับ webhook จาก LINE/FB
├── static/src/
│   ├── js/chatbot_dashboard.js    # OWL Analytics Dashboard
│   └── xml/chatbot_dashboard.xml
├── security/ir.model.access.csv
└── data/ir_cron_data.xml
```

**Features ที่ต้องมีครบ:**

| Feature | Tech ที่ใช้ |
|---|---|
| รับ webhook จาก LINE/FB | HTTP Controller |
| บันทึกบทสนทนา | TransientModel + Model |
| Analytics computed fields | `@api.depends` |
| OWL Dashboard + กราฟ | OWL + Chart.js |
| PDF Report ประจำเดือน | QWeb Report |
| Auto-archive sessions เก่า | Cron Job |
| Email alert session ค้าง | Cron + Email Template |
| Access control | Security Groups + Record Rules |
| Chatter log ทุก status | `mail.thread` + tracking |

---

## 📊 Timeline สรุป

| Phase | สัปดาห์ | หัวข้อ | Output |
|---|---|---|---|
| 0 | 1–2 | Environment + Architecture | Dev setup พร้อม |
| 1 | 3–4 | Core Apps (User + Dev POV) | เข้าใจ business flow |
| 2 | 5–7 | Backend Python + ORM | Custom model สมบูรณ์ |
| 3 | 8–9 | Views + QWeb | Full UI + PDF reports |
| 4 | 10–11 | JavaScript + OWL | Dashboard + widget |
| 5 | 12–13 | Cron, Mail, Security | Production-ready |
| 6 | 14–15 | API + Integration | External connectivity |
| 7 | 16 | Capstone: `theassist_crm` | Module deploy ได้เลย |

---

## 📖 Resources

- **Odoo Tutorial (Estate):** https://www.odoo.com/documentation/17.0/tutorials/
- **ORM API Reference:** https://www.odoo.com/documentation/17.0/developer/reference/backend/orm.html
- **View Reference:** https://www.odoo.com/documentation/17.0/developer/reference/backend/views.html
- **OWL Framework:** https://github.com/odoo/owl
- **Odoo Source (17.0):** https://github.com/odoo/odoo/tree/17.0
- **OCA Modules:** https://github.com/OCA

---

*Odoo 17 Community Edition | สร้างสำหรับ P' Jane — The Assist Project | มีนาคม 2026*
