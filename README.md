<Window x:Class="SistemaFacturacionBase.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Sistema de Facturación Básico" Height="450" Width="600" WindowStartupLocation="CenterScreen">
    <Grid Margin="10">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <TextBlock Text="Punto de Venta / Facturación" FontSize="20" FontWeight="Bold" Margin="0,0,0,15" Grid.Row="0"/>

        <!-- Formulario de entrada -->
        <StackPanel Grid.Row="1" Orientation="Horizontal" Margin="0,0,0,10">
            <StackPanel Margin="0,0,10,0">
                <TextBlock Text="Descripción:"/>
                <TextBox x:Name="txtDescripcion" Width="200"/>
            </StackPanel>
            <StackPanel Margin="0,0,10,0">
                <TextBlock Text="Cantidad:"/>
                <TextBox x:Name="txtCantidad" Width="80"/>
            </StackPanel>
            <StackPanel Margin="0,0,10,0">
                <TextBlock Text="Precio ($):"/>
                <TextBox x:Name="txtPrecio" Width="80"/>
            </StackPanel>
            <Button Content="Agregar a Factura" Width="120" Height="25" Margin="10,15,0,0" Click="BtnAgregar_Click" Background="#FF4CAF50" Foreground="White"/>
        </StackPanel>

        <!-- Tabla de Productos -->
        <DataGrid x:Name="dgFactura" Grid.Row="2" AutoGenerateColumns="False" CanUserAddRows="False" IsReadOnly="True" Margin="0,10,0,10">
            <DataGrid.Columns>
                <DataGridTextColumn Header="Descripción" Binding="{Binding Descripcion}" Width="*"/>
                <DataGridTextColumn Header="Cantidad" Binding="{Binding Cantidad}" Width="80"/>
                <DataGridTextColumn Header="Precio" Binding="{Binding Precio, StringFormat=C}" Width="100"/>
                <DataGridTextColumn Header="Subtotal" Binding="{Binding Subtotal, StringFormat=C}" Width="120"/>
            </DataGrid.Columns>
        </DataGrid>

        <!-- Total -->
        <StackPanel Grid.Row="3" Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,10,0,0">
            <TextBlock Text="TOTAL: " FontSize="22" FontWeight="Bold"/>
            <TextBlock x:Name="txtTotal" Text="$0.00" FontSize="22" FontWeight="Bold" Foreground="#FFD32F2F"/>
        </StackPanel>
    </Grid>
</Window>
