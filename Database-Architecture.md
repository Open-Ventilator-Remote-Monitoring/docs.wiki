### Proposed Rails/Postgres Database Architecture:

![](https://docs.google.com/drawings/d/e/2PACX-1vTlYFurGofb3r58xmC3vQ_jC9nsgqBIremq6gHsDykJwIJvsyiGh4UPpSo79-nVI-FilTT7yiS7CTIZ/pub?w=878&h=665)

```ruby
ActiveRecord::Schema.define(version: xxxxxxxxxxx) do

  create_table "clusters", force: :cascade do |t|
    t.string "name"
    t.text "description"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.integer "organization_id"
    t.index ["organization_id"], name: "index_clusters_on_organization_id"
  end

  create_table "organizations", force: :cascade do |t|
    t.string "name"
    t.text "description"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end

  create_table "ventilators", force: :cascade do |t|
    t.string "name"
    t.string "serial_number"
    t.string "hostname"
    t.string "api_key"
    t.text "notes"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.string "ventilator_user"
    t.string "ventilator_password"
    t.integer "cluster_id"
    t.integer "user_id"
    t.integer "sort"
    t.index ["cluster_id"], name: "index_ventilators_on_cluster_id"
    t.index ["user_id"], name: "index_ventilators_on_user_id"
  end

  create_table "users", force: :cascade do |t|
    t.string "email", default: "", null: false
    t.string "encrypted_password", default: "", null: false
    t.string "reset_password_token"
    t.datetime "reset_password_sent_at"
    t.datetime "remember_created_at"
    t.integer "sign_in_count", default: 0, null: false
    t.datetime "current_sign_in_at"
    t.datetime "last_sign_in_at"
    t.string "current_sign_in_ip"
    t.string "last_sign_in_ip"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.integer "organization_id"
    t.integer "role"
    t.string "name"
    t.text "bio"
    t.index ["email"], name: "index_users_on_email", unique: true
    t.index ["organization_id"], name: "index_users_on_organization_id"
    t.index ["reset_password_token"], name: "index_users_on_reset_password_token", unique: true
  end

end

```