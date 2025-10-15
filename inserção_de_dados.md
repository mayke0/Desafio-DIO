-- CLIENTES
insert into cliente (nome, cpf, telefone, endereco) values
('João Silva','12345678901','21999999999','Rua A, 100'),
('Maria Souza','98765432100','21988888888','Rua B, 200'),
('OficinaX',null,'2133333333','Av. Central, 500');

-- VEÍCULOS
insert into veiculo (idCliente, placa, marca, modelo, ano) values
(1,'ABC1234','Fiat','Uno',2010),
(2,'XYZ9876','VW','Gol',2015);

-- MECÂNICOS
insert into mecanico (nome, especialidade, telefone) values
('Carlos Mecânico','Motor','21977777777'),
('Pedro Mecânico','Suspensão','21966666666');

-- SERVIÇOS
insert into servico (descricao, preco) values
('Troca de óleo',100.00),
('Alinhamento',150.00),
('Revisão completa',500.00);

-- PEÇAS
insert into peca (nome, preco, estoque) values
('Filtro de óleo',30.00,20),
('Pneu Aro 15',250.00,10),
('Pastilha de freio',120.00,15);

-- ORDEM DE SERVIÇO
insert into ordem_servico (idCliente, idVeiculo, data_abertura, status) values
(1,1,'2025-10-10','Em andamento'),
(2,2,'2025-10-12','Aberta');

-- OS_SERVIÇO
insert into os_servico (idOS, idServico, idMecanico, quantidade) values
(1,1,1,1),
(1,2,2,1),
(2,3,1,1);

-- OS_PEÇA
insert into os_peca (idOS, idPeca, quantidade) values
(1,1,1),
(1,2,2),
(2,3,1);

-- PAGAMENTOS
insert into pagamento (idOS, valor, forma_pagamento, data_pagamento) values
(1,480.00,'Cartão','2025-10-13');

select nome, telefone from cliente;

select * from veiculo
where ano > 2012;

select os.idOS,
       sum(s.preco * oss.quantidade) + sum(p.preco * osp.quantidade) as valor_total
from ordem_servico os
join os_servico oss on os.idOS = oss.idOS
join servico s on oss.idServico = s.idServico
join os_peca osp on os.idOS = osp.idOS
join peca p on osp.idPeca = p.idPeca
group by os.idOS;

select nome, especialidade
from mecanico
order by nome asc;

select c.nome, count(o.idOS) as total_os
from cliente c
join ordem_servico o on c.idCliente = o.idCliente
group by c.idCliente
having count(o.idOS) > 1;

select o.idOS, c.nome as cliente, v.modelo as veiculo,
       s.descricao as servico, m.nome as mecanico, p.nome as peca
from ordem_servico o
join cliente c on o.idCliente = c.idCliente
join veiculo v on o.idVeiculo = v.idVeiculo
join os_servico oss on o.idOS = oss.idOS
join servico s on oss.idServico = s.idServico
join mecanico m on oss.idMecanico = m.idMecanico
join os_peca osp on o.idOS = osp.idOS
join peca p on osp.idPeca = p.idPeca;