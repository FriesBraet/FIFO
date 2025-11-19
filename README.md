import csv
import random


class Batch:
    def __init__(self, quantity, cost_per_unit):
        self.quantity = quantity
        self.cost_per_unit = cost_per_unit

    def __str__(self):
        return f"Batch(quantity={self.quantity}, cost_per_unit={self.cost_per_unit})"


class Product:
    def __init__(self, product_name, holding_cost, stockout_penalty):
        self.product_name = product_name
        self.batches = []          # queue (FIFO)
        self.holding_cost = holding_cost
        self.stockout_penalty = stockout_penalty

    def add_batch(self, quantity, cost_per_unit):
        # nieuwe batch komt achteraan in de queue
        new_batch = Batch(quantity, cost_per_unit)
        self.batches.append(new_batch)

    def fulfill_demand(self, demand):
        remaining = demand

        # NU: werk altijd met de EERSTE batch (index 0) → FIFO
        while remaining > 0 and self.batches:
            front_batch = self.batches[0]   # oudste batch eerst

            if front_batch.quantity > remaining:
                front_batch.quantity -= remaining
                remaining = 0
            else:
                remaining -= front_batch.quantity
                # volledige batch opgebruikt → verwijder van VOOR
                self.batches.pop(0)

        if remaining == 0:
            return 0
        else:
            return remaining * self.stockout_penalty

    def calculate_holding_cost(self):
        total_quantity = 0
        for batch in self.batches:
            total_quantity += batch.quantity
        return total_quantity * self.holding_cost

    def __str__(self):
        lines = [f"Product {self.product_name}:"]
        for batch in self.batches:
            lines.append(str(batch))
        return "\n".join(lines)


class Inventory_Manager:
    def __init__(self):
        self.products = {}

    def add_product(self, product_name, holding_cost, stockout_penalty):
        if product_name in self.products:
            print(f"Product {product_name} already exists.")
        else:
            self.products[product_name] = Product(product_name, holding_cost, stockout_penalty)

    def restock_product(self, product_name, quantity, cost_per_unit):
        if product_name not in self.products:
            print(f"Product {product_name} not found")
        else:
            product = self.products[product_name]
            product.add_batch(quantity, cost_per_unit)

    def simulate_demand(self, min_demand=0, max_demand=20):
        demand = {}
        for name in self.products:
            demand[name] = random.randint(min_demand, max_demand)
        return demand

    def simulate_day(self, demand):
        total_holding_cost = 0
        total_stockout_cost = 0

        for name, product in self.products.items():
            product_demand = demand.get(name, 0)
            stockout_cost = product.fulfill_demand(product_demand)
            total_stockout_cost += stockout_cost
            holding_cost = product.calculate_holding_cost()
            total_holding_cost += holding_cost

        return total_holding_cost, total_stockout_cost

    def save_to_csv(self, filename):
        with open(filename, "w", newline="") as file:
            writer = csv.writer(file)
            for name, product in self.products.items():
                for batch in product.batches:
                    writer.writerow([name, batch.quantity, batch.cost_per_unit])

    def load_from_csv(self, filename):
        with open(filename, "r") as file:
            reader = csv.reader(file)
            for row in reader:
                product_name = row[0]
                quantity = int(row[1])
                cost_per_unit = float(row[2])

                if product_name not in self.products:
                    self.products[product_name] = Product(product_name, holding_cost=0, stockout_penalty=0)
                self.products[product_name].add_batch(quantity, cost_per_unit)

    def print_inventory(self):
        print("Current Inventory:")
        for product in self.products.values():
            print(product)
            print()


def main():
    inventory_manager = Inventory_Manager()

    inventory_manager.add_product("Widget", holding_cost=2, stockout_penalty=10)
    inventory_manager.add_product("Gadget", holding_cost=3, stockout_penalty=15)

    inventory_manager.restock_product("Widget", 100, 2.5)  # komt eerst binnen → eerst gebruikt
    inventory_manager.restock_product("Widget", 50, 2.0)   # komt later binnen → daarna
    inventory_manager.restock_product("Gadget", 70, 3.0)

    inventory_manager.print_inventory()

    demand = inventory_manager.simulate_demand()
    print("Simulated demand:", demand)

    holding_cost, stockout_cost = inventory_manager.simulate_day(demand)
    print("Total Holding Cost:", holding_cost)
    print("Total Stockout Cost:", stockout_cost)

    inventory_manager.save_to_csv("inventory.csv")


if __name__ == "__main__":
    main()
# FIFO
