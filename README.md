import uuid
from typing import List, Dict, Optional

# =====================================================================
# DOMAIN LAYER
# =====================================================================
class Product:
    def __init__(self, id: Optional[str], name: str, price: float):
        self.id = id if id else str(uuid.uuid4())
        self.name = name
        self.price = price

    def to_dict(self) -> dict:
        return {"id": self.id, "name": self.name, "price": self.price}

class IProductRepository:
    def insert(self, product: Product) -> Product: pass
    def get_all(self) -> List[Product]: pass

# =====================================================================
# INFRASTRUCTURE LAYER
# =====================================================================
class MemoryProductRepository(IProductRepository):
    def __init__(self):
        self._db: Dict[str, Product] = {}

    def insert(self, product: Product) -> Product:
        self._db[product.id] = product
        return product

    def get_all(self) -> List[Product]:
        return list(self._db.values())

# =====================================================================
# APPLICATION LAYER
# =====================================================================
class CreateProductDto:
    def __init__(self, name: str, price: float):
        if not name:
            raise ValueError("Validation Error: Name cannot be empty.")
        if price <= 0:
            raise ValueError("Validation Error: Price must be greater than 0.")
        self.name = name
        self.price = price

class ProductAppService:
    def __init__(self, repository: IProductRepository):
        self.repository = repository

    def create(self, dto: CreateProductDto) -> dict:
        product = Product(id=None, name=dto.name, price=dto.price)
        saved_product = self.repository.insert(product)
        return saved_product.to_dict()

    def get_list(self) -> List[dict]:
        products = self.repository.get_all()
        return [p.to_dict() for p in products]

# =====================================================================
# PRESENTATION LAYER
# =====================================================================
product_repository = MemoryProductRepository()
product_service = ProductAppService(product_repository)

def api_post_product(payload: dict) -> dict:
    try:
        dto = CreateProductDto(name=payload.get("name", ""), price=payload.get("price", 0.0))
        result = product_service.create(dto)
        return {"status_code": 201, "body": result}
    except Exception as e:
        return {"status_code": 400, "body": {"error": str(e)}}

def api_get_products() -> dict:
    result = product_service.get_list()
    return {"status_code": 200, "body": result}

if __name__ == "__main__":
    print("🚀 Bootstrapping Layered Domain Architecture API...")
    
    req_1 = api_post_product({"name": "Enterprise Server Laptop", "price": 1250.00})
    req_2 = api_post_product({"name": "Mechanical Keyboard", "price": 95.50})
    req_3 = api_post_product({"name": "Broken Widget", "price": -5.00})
    fetch_all_req = api_get_products()
    
    print(f"\n[POST /api/products] - Status: {req_1['status_code']}")
    print(f"Payload Saved: {req_1['body']}")
    
    print(f"\n[POST /api/products] - Status: {req_2['status_code']}")
    print(f"Payload Saved: {req_2['body']}")
    
    print(f"\n[POST /api/products] - Status: {req_3['status_code']}")
    print(f"Server Response: {req_3['body']}")
    
    print(f"\n[GET /api/products] - Status: {fetch_all_req['status_code']}")
    print("Database Contents:")
    for item in fetch_all_req['body']:
        print(f" - ID: {item['id']} | {item['name']} (${item['price']})")


****output****
🚀 Bootstrapping Layered Domain Architecture API...

[POST /api/products] - Status: 201
Payload Saved: {'id': '7f73a5a7-d1d8-4b7b-8395-8ba9483321db', 'name': 'Enterprise Server Laptop', 'price': 1250.0}

[POST /api/products] - Status: 201
Payload Saved: {'id': '11c20162-8e7c-47bc-86f1-da79685e197c', 'name': 'Mechanical Keyboard', 'price': 95.5}

[POST /api/products] - Status: 400
Server Response: {'error': 'Validation Error: Price must be greater than 0.'}

[GET /api/products] - Status: 200
Database Contents:
 - ID: 7f73a5a7-d1d8-4b7b-8395-8ba9483321db | Enterprise Server Laptop ($1250.0)
 - ID: 11c20162-8e7c-47bc-86f1-da79685e197c | Mechanical Keyboard ($95.5)
