
# ShopMind AI - Database Design

## Database
MongoDB Atlas

## Database Name
shopmind

## Collections

1. users
2. categories
3. products
4. carts
5. orders
6. conversations
7. messages
8. knowledge_chunks (future RAG)

## Relationships

- User -> Cart: One-to-One
- User -> Orders: One-to-Many
- User -> Conversations: One-to-Many
- Conversation -> Messages: One-to-Many
- Category -> Products: One-to-Many
- Cart -> Products: Many-to-Many through cart items
- Order -> Products: Many-to-Many through order items

## Important Indexes

- users.email: Unique
- products.slug: Unique
- products.category: Index
- products.price: Index
- carts.user: Unique
- orders.user: Index
- messages.conversation: Index

## Security

- Passwords stored as bcrypt hashes.
- Customer data protected by authorization.
- Database credentials stored in environment variables.
- Admin operations protected by role-based authorization.

## Future AI Support

- Conversation history
- Product embeddings
- Document chunks
- MongoDB Atlas Vector Search
