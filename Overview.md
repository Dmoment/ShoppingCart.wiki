# React and Rails Shopping Cart

## Features with Overview
I have incorporated all the required functionalities to build a shopping cart app. I have built it on an assessment basis approach. So, there might be some refactoring or some minor features that are still pending but on a bigger picture, it has all the things that are required for the shopping cart app to work.

* **User is able to:**
  - View all products
  - Add/ remove products to/ from cart
  - Add/ reduce quantity of products in cart
  - Checkout cart by submitting order
  - Enter order details   

## Models
There are four tables I have used.

1. **Product**:
  - Stores individual products and their details
    - has_many cart_items, dependent: :destroy 
 ```ruby
create_table "products", force: :cascade do |t|
    t.string "name", null: false
    t.float "price", null: false
    t.text "description"
    t.datetime "created_at", precision: 6, null: false
    t.datetime "updated_at", precision: 6, null: false
    t.integer "instock"
    t.integer "locking_version", default: 0, null: false
  end
```
 


2. **CartItem**:
  - Join Table which bridges Product and Cart. Needed to add multiple quantities of each product to Cart (see below)
    - belongs_to :product
    - belongs_to :cart
    - belongs_to :order 
   - has_many cart_items, dependent: :destroy 
 ```ruby
create_table "cart_items", force: :cascade do |t|
    t.integer "quantity", null: false
    t.integer "product_id", null: false
    t.integer "cart_id"
    t.datetime "created_at", precision: 6, null: false
    t.datetime "updated_at", precision: 6, null: false
    t.integer "order_id"
  end
``` 


3. **Cart**:
  - Create a new instance each time a new session occurs to keep track of added products throughout the app. Used to store Product CartItems before proceeding to new Order checkout and it belongs to user
    - has_many :cart_items
    - has_many :products, through: cart_items 
    -  belongs_to :user
```ruby
create_table "carts", force: :cascade do |t|
    t.datetime "created_at", precision: 6, null: false
    t.datetime "updated_at", precision: 6, null: false
    t.uuid "user_id"
  end
```  


4. **Order**:
  - New model created from Cart page after user is happy to checkout. The model captures shipping details and then CartItems are transferred from Cart to Order. It also belongs to user
    - has_many cart_items, dependent: :destroy
    -  belongs_to :user  
```ruby
 create_table "orders", force: :cascade do |t|
    t.string "name", null: false
    t.string "email", null: false
    t.text "address", null: false
    t.datetime "created_at", precision: 6, null: false
    t.datetime "updated_at", precision: 6, null: false
    t.float "total_price", null: false
    t.uuid "user_id", null: false
  end
```  
## Cart Functionality

### Carts 
I want the Cart to be accessible throughout the entire app so I have to store it in the application_controller. I want to create a new Cart model each time a user visits the site and store that cart_id in a session[:cart_id]. This will let us track the same cart and its contents throughout the application. This will make it run before all actions.  
The code logic below is two fold:
1. If a session[:cart_id] already exists then find the Cart with that id, if there is no cart with that id then set the session id to nil.
2. If there is no session[:cart_id] associated with the current_user then create a new cart and store it in the users session id
3. Implemented it in SetCurrentCartService object  
```ruby
 def current_cart
      @cart = CurrentCart::SetCurrentCartService.call(session[:cart_id], current_user)
      @cart.set_current_cart
      @current_cart = @cart.current_cart
      session[:cart_id] = @cart.cart_id
    end
```  
SetCurrentCartService
```ruby
 class CurrentCart::SetCurrentCartService
  attr_reader :cart_id, :current_cart

  def initialize(cart_id, current_user)
    @cart_id = cart_id
    @current_user = current_user
  end

  def self.call(*args)
    new(*args)
  end

  def set_current_cart
    if @cart_id
      session_cart
    elsif @current_user
      current_user_cart
    else
      destroy_cart
    end
  end

  private
    def session_cart
      @current_cart = Cart.find_by(id: @cart_id)
    end

    def current_user_cart
      @current_cart =  @current_user.cart.present? ? @current_user.cart : Cart.create(user_id: @current_user.id)
      @cart_id = @current_cart.id
    end

    def destroy_cart
      @current_cart = nil
      @cart_id = nil
    end
end
```

### Product Functionality
Every product has an image that is polymorphically associated with the active_storage_attachment table. This table is provided by an active storage library. Active storage facilitates storing and managing images remotely on S3. I have stored all these images in the S3 bucket that I have created and fetched their URL with an active storage helper method

## CartItem
CartItems includes the most logic as it joins all models together: Product, Cart, and Order. I wanted to perform below key actions with the CartItem model:
1. **Create CreateCartItem**:
  1. **Controller logic**: It will insert product and cart into the cart_item on creation

  ```ruby

  def create
    product = Product.find(params[:product_id])
    current_cart = @current_cart

    @cart_item = CartItem.new
    @cart_item.cart = current_cart
    @cart_item.product = product

    if @cart_item.save
      render status: :ok, json: { notice: "Product Added to the cart", cart_id: current_cart.id }
    else
      errors = @cart_item.errors.full_messages.to_sentence
      render status: :unprocessable_entity, json: { error: errors  }
    end
  end
  ```
   2. Increment and decrement quantity

  ```ruby
def increment_quantity
    @cart_item.quantity += 1
    if @cart_item.save
      render status: :ok, json: { quantity: @cart_item.quantity }
    else
      render status: :unprocessable_entity,
        json: { error: @cart_item.errors.full_messages.to_sentence }
    end
  end

  def decrement_quantity
    @cart_item.quantity -= 1 if @cart_item.quantity > 1
    if @cart_item.save
      render status: :ok, json: { quantity: @cart_item.quantity }
    else
      render status: :unprocessable_entity,
        json: { error: @cart_item.errors.full_messages.to_sentence }
    end
  end
  ```
## Order

### Orders Controller
**Create**: Create method takes below logical steps:
1. Instantiate a new Order variable passing in the params which have its attributes. (build_order)
2. Then before saving, iterate through the current_cart's cart_items and append them to the new order variable. Then I assigned the cart_id of the cart_item to nil - NOTE: THIS IS IMPORTANT AS IT STOPS THE CART_ITEMS BEING DELETED AFTER WE DESTROY THE CART LATER. (Associate cart items to order)
3. Insert total price to order variable from current_cart total. (insert_total_price)
4. Insert current user to the order variable. (insert user to order)
5. Save the order after appending all details 
6. Destroy the cart and set the session[:cart_id] = nil as the order and cart has been fulfilled and the user can start shopping for a new order. Redirect to order history page where user can get the order details

```ruby
def create
    @order = Order::CreateOrderService.call(order_params, product_params, @current_cart, session[:cart_id], current_user)
    if @order.persisted?
      dissociate_cart
      render status: :ok, json: { notice: "Your order is placed." }
    else
      errors = @order.errors.full_messages.to_sentence
      render status: :unprocessable_entity, json: { error: errors  }
    end
  rescue ActiveRecord::StaleObjectError
    render status: :unprocessable_entity, json: { error: "Product is locked by other customer please place order again"  }
  end
```
CreateOrderService
```ruby
# frozen_string_literal: true

class Order::CreateOrderService
  def initialize(order_params, product_params, current_cart, cart_id, current_user)
    @order_params = order_params
    @product_params = product_params
    @current_cart = current_cart
    @cart_id = cart_id
    @current_user = current_user
  end

  def self.call(*args)
    new(*args).save
  end

  def save
    build_order
    associate_cart_items
    insert_total_price
    insert_user_to_order
    delete_cart if @order.save
    @order
  end

  private
    def build_order
      @order = Order.new(@order_params)
    end

    def associate_cart_items
      @current_cart.cart_items.each do |item|
        @product = item.product
        @product.original_locking_version = original_locking_version(item)
        @order.cart_items << item
        item.cart_id = nil
        products_left_in_stock = @product.instock - item.quantity
        if products_left_in_stock >= 0
          @product.update(instock: products_left_in_stock)
        else
          @order.insufficient_product_instock = true
        end
      end
    end

    def insert_total_price
      @order.total_price = @current_cart.cart_total
    end

    def insert_user_to_order
      @order.user = @current_user
    end

    def original_locking_version(item)
      @product_params.to_h.dig("products").map { |it| it["locking_version"] if item.product.id == it["id"] }.compact.first
    end

    def delete_cart
      Cart.find(@cart_id).delete
    end
end

```
   7. When multiple instances of users try to buy the same product then there will be a conflict as to which user the product should be assigned to. This conflict is resolved by using an optimistic locking approach. I have created a column named locking version in the product table which stores version number. When two instances of product try to update then it compares the previous locking version to the updated locking version and if the locking version is same then that user can purchase the product otherwise if the locking version is not the same then I have raised ```ActiveRecord::StaleObjectError``` and rescued it in order's controller. This way it prohibits the user from creating an order.
```ruby
validate :optimistic_locking_for_instock, on: :update
  before_update :increment_locking_version

private
  def increment_locking_version
    self.locking_version += 1
  end

  def optimistic_locking_for_instock
    if self.original_locking_version <  self.locking_version
      self.original_locking_version = nil
      raise ActiveRecord::StaleObjectError
    end
  end
```
These are all the major functionalities

Form Frontend perspective on how things will look. I have recorded a video to give you an overview. Below video link attached.
### [Video](https://share.vidyard.com/watch/cQ4chRHDeGYbVqKm8p2XjQ?)
Thank You!
