# 触发器（自动更新 update_time）

```sql
-- 创建更新时间触发器函数
CREATE OR REPLACE FUNCTION update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.update_time = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- 为所有业务表创建触发器
CREATE TRIGGER trigger_update_sys_tenant_timestamp
    BEFORE UPDATE ON sys_tenant
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_dept_timestamp
    BEFORE UPDATE ON sys_dept
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_user_timestamp
    BEFORE UPDATE ON sys_user
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_role_timestamp
    BEFORE UPDATE ON sys_role
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_menu_timestamp
    BEFORE UPDATE ON sys_menu
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_point_timestamp
    BEFORE UPDATE ON inspection_point
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_item_timestamp
    BEFORE UPDATE ON inspection_item
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_time_period_timestamp
    BEFORE UPDATE ON inspection_time_period
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_time_slot_timestamp
    BEFORE UPDATE ON inspection_time_slot
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_route_timestamp
    BEFORE UPDATE ON inspection_route
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_cycle_timestamp
    BEFORE UPDATE ON inspection_cycle
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_suspension_timestamp
    BEFORE UPDATE ON inspection_suspension
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_task_timestamp
    BEFORE UPDATE ON inspection_task
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_record_timestamp
    BEFORE UPDATE ON inspection_record
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_item_result_timestamp
    BEFORE UPDATE ON inspection_item_result
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_notification_timestamp
    BEFORE UPDATE ON sys_notification
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();
```

---
