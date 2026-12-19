cat << 'EOF' > rules.md
# BookNest Issue & Fine Rules

## Book Issue Rules
- Members can borrow up to 3 books at a time.
- Standard loan period is 14 days from the issue date.
- Books may be renewed once for an additional 7 days if no hold is placed.

## Fine Rules
- Late returns incur a fine of ₹10 per day per book.
- Damaged or lost books must be replaced or paid for at full cover price plus a ₹100 processing fee.
EOF

git add rules.md
git commit -m "BN-102: Add book-issue and fine rules in rules.md"
