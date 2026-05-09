CREATE TABLE [dbo].[ChiTietHoaDon] (
    [MaCT]    INT        IDENTITY (1, 1) NOT NULL,
    [MaHD]    INT        NULL,
    [MaSP]    INT        NULL,
    [SoLuong] INT        NULL,
    [DonGia]  FLOAT (53) NULL,
    PRIMARY KEY CLUSTERED ([MaCT] ASC)
);

