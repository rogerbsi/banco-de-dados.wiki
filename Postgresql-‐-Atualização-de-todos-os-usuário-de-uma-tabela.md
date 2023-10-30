UPDATE pg_class SET relowner=(select oid from pg_roles where
rolname='usuario_novo') WHERE relowner=(select oid from pg_roles where
rolname='usuario_antigo');