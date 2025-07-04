## Test Cases

### Test Case 1: Successful Google/Facebook login (existing user)
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-001 | Successful Google/Facebook login (existing user) | User is on login page | 1. Click 'Login with Google'<br>2. Authorize access | Google/Facebook credentials | User is logged in and added to Users table | User is logged in and added to Users table | Passed |

### Test Case 2: Successful Google/Facebook login (new user)
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-002 | Successful Google/Facebook login (new user) | User is on login page | 1. Click 'Login with Google'<br>2. Authorize access | New Google/Facebook credentials | User is registered as 'User' and welcomed | User is registered as 'User' and welcomed | Passed |

### Test Case 3: Assign role upon login
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-003 | Assign role upon login | User logs in via social | 1. Login<br>2. Observe permissions | User type (Guest/User/Admin) | Permissions match role | Permissions match role | Passed |

### Test Case 4: Register and login with email/password
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-004 | Register and login with email/password | User is on registration page | 1. Fill email + password<br>2. Click register<br>3. Login | Email, password | User registered and logged in | User registered and logged in | Passed |

### Test Case 5: Login with wrong password
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-005 | Login with wrong password | User is on login page | 1. Enter wrong password<br>2. Click login | Invalid password | Error message shown | Error message shown | Passed |

### Test Case 6: Login with empty email
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-006 | Login with empty email | User is on login page | 1. Leave email blank<br>2. Click login | Missing email | Error about missing info | Error about missing info | Passed |

### Test Case 7: Guest user permissions
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-007 | Guest user permissions | User is not logged in | 1. Visit product page<br>2. Try to add product | No credentials | User sees products, cannot act | User sees products, cannot act | Passed |

### Test Case 8: User permissions
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-008 | User permissions | User is logged in as User | 1. Add/edit/delete product<br>2. Request swap | User session | Actions are allowed | Actions are allowed | Passed |

### Test Case 9: Admin permissions
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-009 | Admin permissions | Admin is logged in | 1. Block user<br>2. Delete product<br>3. View reports | Admin session | All admin actions succeed | All admin actions succeed | Passed |

### Test Case 10: Add product with valid data
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-010 | Add product with valid data | User is logged in | 1. Go to 'Add Product'<br>2. Fill details<br>3. Submit | Valid product info | Product saved in Products and category table | Product saved in Products and category table | Passed |

### Test Case 11: Add product without name
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-011 | Add product without name | User is logged in | 1. Try to add product without name | Missing name | Error shown | Error shown | Passed |

### Test Case 12: Add product without image
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-012 | Add product without image | User is logged in | 1. Add product without image | Missing image | Product saved with default/no image | Product saved with default/no image | Passed |

### Test Case 13: Edit product with valid data
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-013 | Edit product with valid data | User owns product | 1. Edit product<br>2. Save changes | Updated product info | Product updated | Product updated | Passed |

### Test Case 14: Edit product with invalid data
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-014 | Edit product with invalid data | User owns product | 1. Remove required field<br>2. Save | Missing required field | Error shown | Error shown | Passed |

### Test Case 15: Delete product with no swaps
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-015 | Delete product with no swaps | User owns product | 1. Click delete<br>2. Confirm | Owned product | Product deleted | Product deleted | Passed |

### Test Case 16: Delete product not owned
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-016 | Delete product not owned | User is logged in | 1. Try to delete other's product | Invalid product ID | Error: unauthorized | Error: unauthorized | Passed |

### Test Case 17: Delete product with completed swap
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-017 | Delete product with completed swap | User is logged in | 1. Try to delete swapped product | Swapped product ID | Error: cannot delete swapped item | Error: cannot delete swapped item | Passed |

### Test Case 18: Add puzzle
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-018 | Add puzzle | User is logged in | 1. Add puzzle details<br>2. Submit | Puzzle data | Puzzle saved in Puzzle table | Puzzle saved in Puzzle table | Passed |

### Test Case 19: Update puzzle
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-019 | Update puzzle | User owns puzzle | 1. Edit puzzle<br>2. Save | Updated puzzle info | Puzzle updated | Puzzle updated | Passed |

### Test Case 20: Delete puzzle
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-020 | Delete puzzle | User owns puzzle | 1. Delete puzzle | Puzzle ID | Puzzle deleted, Audit log created | Puzzle deleted, Audit log created | Passed |

### Test Case 21: Add board game
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-021 | Add board game | User is logged in | 1. Add board game<br>2. Submit | Board game info | Game added to Board Games table | Game added to Board Games table | Passed |

### Test Case 22: Update board game
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-022 | Update board game | User owns game | 1. Edit board game<br>2. Save | Updated board game info | Game updated | Game updated | Passed |

### Test Case 23: Delete board game
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-023 | Delete board game | User owns game | 1. Delete game | Game ID | Game deleted, Audit log updated | Game deleted, Audit log updated | Passed |

### Test Case 24: Add book
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-024 | Add book | User is logged in | 1. Add book<br>2. Submit | Book data | Book saved in Books table | Book saved in Books table | Passed |

### Test Case 25: Update book
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-025 | Update book | User owns book | 1. Edit book<br>2. Save | Updated book info | Book updated | Book updated | Passed |

### Test Case 26: Delete book
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-026 | Delete book | User owns book | 1. Delete book | Book ID | Book deleted, Audit log updated | Book deleted, Audit log updated | Passed |

### Test Case 27: Search product by filters
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-027 | Search product by filters | User is on homepage | 1. Search by name/location/tags | Search keywords | Relevant products shown | Relevant products shown | Passed |

### Test Case 28: Filter by tags
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-028 | Filter by tags | User searched items | 1. Select tag filter | Selected tags | Search results filtered | Search results filtered | Passed |

### Test Case 29: Offer product for exchange
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-029 | Offer product for exchange | User is logged in | 1. Go to product<br>2. Click 'Offer swap' | Product A, Product B | Exchange request created | Exchange request created | Passed |

### Test Case 30: Approve swap
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-030 | Approve swap | User received request | 1. Approve request | Request ID | Status updated to Approved | Status updated to Approved | Passed |

### Test Case 31: Complete swap
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-031 | Complete swap | Exchange approved | 1. Confirm exchange done | Exchange ID | Exchange saved to history | Exchange saved to history | Passed |

### Test Case 32: Reject swap
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-032 | Reject swap | User received request | 1. Reject request | Request ID | Status updated to Rejected | Status updated to Rejected | Passed |

### Test Case 33: Start new chat
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-033 | Start new chat | Exchange request approved | 1. Open chat | User IDs, product IDs | New Chat entry created | New Chat entry created | Passed |

### Test Case 34: Send chat message
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-034 | Send chat message | Chat is open | 1. Type message<br>2. Send | Message text | Message saved and shown | Message saved and shown | Passed |

### Test Case 35: View chat
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-035 | View chat | User in chat | 1. Open chat thread | Chat ID | All messages displayed | All messages displayed | Passed |

### Test Case 36: Log admin actions
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-036 | Log admin actions | Admin deletes product | 1. Delete product | Product ID | Audit log entry created | Audit log entry created | Passed |

### Test Case 37: Log user ban
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-037 | Log user ban | Admin bans user | 1. Block user | User ID | Log entry with action + timestamp | Log entry with action + timestamp | Passed |

### Test Case 38: Log item edit
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-038 | Log item edit | Admin edits item | 1. Edit item | Item ID + change | Log entry includes details | Log entry includes details | Passed |

### Test Case 39: Send notification
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-039 | Send notification | Event occurs | 1. Trigger event | Notification details | Notification saved to table | Notification saved to table | Passed |

### Test Case 40: Mark notification read
| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Results | Pass / Fail |
|---------|------------------|----------------|------------|--------------------|------------------|----------------|-------------|
| TC-040 | Mark notification read | User views notification | 1. Open notification | Notification ID | Status updated to 'Read' | Status updated to 'Read' | Passed |
