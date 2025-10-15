drop database if exists oficina;
create database oficina;
use oficina;

-- CLIENTES
create table cliente (
    idCliente int auto_increment primary key,
    nome varchar(100) not null,
    cpf char(11) unique,
    cnpj char(14) unique,
    telefone varchar(15),
    endereco varchar(150),
    constraint chk_tipo_cliente check (
        (cpf is not null and cnpj is null) or
        (cnpj is not null and cpf is null)
    )
);

-- VEÍCULOS
create table veiculo (
    idVeiculo int auto_increment primary key,
    idCliente int,
    placa char(7) unique not null,
    marca varchar(50),
    modelo varchar(50),
    ano int,
    foreign key (idCliente) references cliente(idCliente)
);

-- MECÂNICOS
create table mecanico (
    idMecanico int auto_increment primary key,
    nome varchar(100) not null,
    especialidade varchar(100),
    telefone varchar(15)
);

-- SERVIÇOS
create table servico (
    idServico int auto_increment primary key,
    descricao varchar(100) not null,
    preco decimal(10,2) not null
);

-- PEÇAS
create table peca (
    idPeca int auto_increment primary key,
    nome varchar(100) not null,
    preco decimal(10,2) not null,
    estoque int default 0
);

-- ORDEM DE SERVIÇO
create table ordem_servico (
    idOS int auto_increment primary key,
    idCliente int,
    idVeiculo int,
    data_abertura date not null,
    data_fechamento date,
    status enum('Aberta','Em andamento','Concluída','Cancelada') default 'Aberta',
    foreign key (idCliente) references cliente(idCliente),
    foreign key (idVeiculo) references veiculo(idVeiculo)
);

-- RELACIONAMENTO OS ↔ SERVIÇOS
create table os_servico (
    idOS int,
    idServico int,
    idMecanico int,
    quantidade int default 1,
    primary key (idOS, idServico, idMecanico),
    foreign key (idOS) references ordem_servico(idOS),
    foreign key (idServico) references servico(idServico),
    foreign key (idMecanico) references mecanico(idMecanico)
);

-- RELACIONAMENTO OS ↔ PEÇAS
create table os_peca (
    idOS int,
    idPeca int,
    quantidade int not null,
    primary key (idOS, idPeca),
    foreign key (idOS) references ordem_servico(idOS),
    foreign key (idPeca) references peca(idPeca)
);

-- PAGAMENTOS
create table pagamento (
    idPagamento int auto_increment primary key,
    idOS int,
    valor decimal(10,2),
    forma_pagamento enum('Dinheiro','Cartão','Pix','Boleto'),
    data_pagamento date,
    foreign key (idOS) references ordem_servico(idOS)
);